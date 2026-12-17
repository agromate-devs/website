---
title: Inactive Agrosmart cleanup
description: Automatically remove the Agrosmarts that stopped sending data, with a scheduled job that calls the server.
section: Getting started
section_order: 3
order: 13
---

# Inactive Agrosmart cleanup

An Agrosmart that is thrown away, reset or never switched on again keeps its MQTT user on the broker, its row in the
server database and its metrics in InfluxDB. The server can clean them up on its own: the `DELETE /delete_inactive`
endpoint removes the Agrosmarts that sent no message for a week, and a small **cron job** calls it once a day.

The cleanup is optional: without it, inactive Agrosmarts simply stay in the app until their owner deletes them.

This guide assumes you already have a working server, as described in [First steps](/docs?article=first_steps).

## What the cleanup does

At every run the server reads from InfluxDB the time of the **last message** of every device and then:

| Device                                                                  | Default                   | What happens                                                                                                                   |
| ----------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Agrosmart silent for at least `days` days                               | 7 days                    | **Deleted**, exactly as when the owner deletes it from the app: database row, MQTT user, metrics, and a `delete` command to it |
| Agrosmart silent for at least `warnDays` days, but less than `days`     | 5 days                    | Its owner receives a **push notification**                                                                                     |
| Device with metrics in InfluxDB but not in the database (an **orphan**) | always, whatever the date | Its metrics and its MQTT user, if any, are deleted                                                                             |
| Agrosmart that never sent a message                                     | –                         | Left alone, so a just-paired Agrosmart is never deleted                                                                        |

Every message counts, not only the sensor readings: irrigation and humidification events keep an Agrosmart alive too.

The warning looks like this:

> _Greenhouse 1 is offline_ Greenhouse 1 has not sent data for 5 days: it will be removed in 2 days

It is sent through Firebase like the other alerts, so it needs [push notifications](/docs?article=push_notifications)
to be configured. Without Firebase, the warnings are only written to the server log and the cleanup works the same. The
server stores nothing about the warnings: with a daily job the owner receives one warning a day until the Agrosmart
comes back online or is deleted.

> [!WARNING]
> Deleting an Agrosmart can't be undone: if it comes back online after being deleted, for example after a long holiday
> or a power cut, its owner has to [pair it again](/docs?article=pairing). Choose `days` long enough for your use, and
> run the cleanup in dry run first, as described below.

> [!IMPORTANT]
> "Never sent a message" actually means "no message within the **retention** of the InfluxDB bucket". With the
> [First steps](/docs?article=first_steps) setup the bucket keeps the data forever, which is fine. If you set a
> retention, keep it longer than `days`: otherwise the metrics of a switched off Agrosmart expire before the cleanup
> sees them, and the Agrosmart is treated as never seen and is never deleted.

## 1. Creating the cleanup user

The endpoint deletes the Agrosmarts of every user, so it needs its own permission, `DELETE_INACTIVE`: the `admin` role
has it, normal users don't. The cron job stores its password in a file, so don't use your admin account: create a
dedicated user, for example `cleanup`, whose **only** permission is `DELETE_INACTIVE`. If its password leaks, it can't
read or change anything else.

1. Register the `cleanup` user from the app, like any other user. It gets the default `user` role.
2. You need an admin account to change its permissions. If you don't have one yet, give the `admin` role to your own
   user (`agromate` is the `container_name` of the server in the Docker Compose file):

   ```bash
   docker exec agromate npx tsx prisma/makeAdmin.ts youruser
   ```

3. Log in as the admin and keep the session token (see **Trying it by hand** below for the format of the response):

   ```bash
   ADMIN_TOKEN=$(curl -s -u 'youruser:yourpassword' http://your-ip:3000/login | jq -r '.message | fromjson | .token')
   ```

4. Remove all the roles of `cleanup` and grant it `DELETE_INACTIVE` directly:

   ```bash
   curl -s -X PUT -H "Authorization: $ADMIN_TOKEN" -H 'Content-Type: application/json' \
       -d '{"username": "cleanup", "roles": []}' http://your-ip:3000/user_role
   curl -s -X PATCH -H "Authorization: $ADMIN_TOKEN" -H 'Content-Type: application/json' \
       -d '{"username": "cleanup", "permissions": ["DELETE_INACTIVE"]}' http://your-ip:3000/permission
   ```

5. Check the result: `cleanup` must have no roles and only `DELETE_INACTIVE` in its permissions.

   ```bash
   curl -s -H "Authorization: $ADMIN_TOKEN" "http://your-ip:3000/users?search=cleanup" | jq
   ```

The same requests are in the Swagger UI at `http://your-ip:3000/docs`, under **Admin**.

## 2. Configuring the server

One optional variable in the server `.env` file:

| Variable                   | Default | Description                                                                                       |
| -------------------------- | ------- | ------------------------------------------------------------------------------------------------- |
| `INACTIVE_CLEANUP_DRY_RUN` | unset   | When `true`, the cleanup only lists what it would do, unless the request sets `dryRun` explicitly |

Start with the dry run enabled:

```bash
INACTIVE_CLEANUP_DRY_RUN=true
```

and recreate the container:

```bash
docker compose up -d agromate-server
```

## 3. Trying it by hand

Log in as the `cleanup` user: the session token is in the `message` field of the response, encoded as JSON.

```bash
TOKEN=$(curl -s -u 'cleanup:thepassword' http://your-ip:3000/login | jq -r '.message | fromjson | .token')
```

Then call the cleanup. `dryRun=true` makes sure nothing is changed, whatever the `.env` says:

```bash
curl -s -X DELETE -H "Authorization: $TOKEN" "http://your-ip:3000/delete_inactive?days=7&warnDays=5&dryRun=true" | jq
```

```json
{
  "success": true,
  "message": "Dry run: nothing was changed",
  "data": {
    "dryRun": true,
    "deleted": [
      { "macAddress": "A1B2C3D4E5F6", "username": "mario", "lastSeen": "2026-12-03T18:20:11.000Z" }
    ],
    "warned": [],
    "orphans": [{ "macAddress": "0A1B2C3D4E5F", "lastSeen": "2026-06-14T09:02:45.000Z" }],
    "failed": []
  }
}
```

| Field     | Content                                                                            |
| --------- | ---------------------------------------------------------------------------------- |
| `deleted` | Agrosmarts deleted (or that would be deleted, in dry run), with their last message |
| `warned`  | Agrosmarts whose owner was warned                                                  |
| `orphans` | Devices without an Agrosmart in the database whose data was deleted                |
| `failed`  | MAC addresses whose cleanup failed, see the server log. `success` is then `false`  |

The same endpoint is in the Swagger UI at `http://your-ip:3000/docs`, under **Agrosmart**.

When you are done, close the session:

```bash
curl -s -X DELETE -H "Authorization: $TOKEN" http://your-ip:3000/logout
```

## 4. Scheduling the cleanup

The cleanup runs in a tiny Alpine container with `crond`, added to the Docker Compose stack. In the folder of the
`docker-compose.yaml` file, create a `cleanup` folder with two files.

`cleanup/cleanup.env`, with the credentials of the `cleanup` user and the cleanup settings:

```bash
SERVER_URL=http://agromate-server:3000
CLEANUP_USER=cleanup
CLEANUP_PASSWORD=thepassword
# Days without messages before the deletion and before the warning
DAYS=7
WARN_DAYS=5
```

`cleanup/cleanup.sh`, which logs in, calls the cleanup and logs out:

```sh
#!/bin/sh
# Cleanup of the inactive Agrosmarts: https://agromate-devs.github.io/website/docs?article=inactive_cleanup
set -eu
. "$(dirname "$0")/cleanup.env"

# curl is not piped into jq directly, so that set -e stops the script when a request fails
LOGIN=$(curl -fsS -u "$CLEANUP_USER:$CLEANUP_PASSWORD" "$SERVER_URL/login")
TOKEN=$(echo "$LOGIN" | jq -r '.message | fromjson | .token')
# Close the session at the end, otherwise every run leaves one open for a month
trap 'curl -fsS -X DELETE -H "Authorization: $TOKEN" "$SERVER_URL/logout" > /dev/null' EXIT

RESULT=$(curl -fsS -X DELETE -H "Authorization: $TOKEN" "$SERVER_URL/delete_inactive?days=$DAYS&warnDays=$WARN_DAYS")
echo "$(date) cleanup: $(echo "$RESULT" | jq -c .)"
```

The script doesn't pass `dryRun`, so the server decides with `INACTIVE_CLEANUP_DRY_RUN`.

Protect the file with the password:

```bash
chmod 600 cleanup/cleanup.env
```

Add the service to `docker-compose.yaml`:

```yaml
agrosmart-cleanup:
  image: alpine:3.21
  container_name: agrosmart-cleanup
  restart: unless-stopped
  depends_on:
    - agromate-server
  environment:
    - TZ=Europe/Rome
  volumes:
    - ./cleanup:/cleanup:ro
  # Every day at 3:00. The output of the job goes to the container log (stdout of crond, PID 1)
  command: >
    sh -c "apk add --no-cache curl jq tzdata &&
           echo '0 3 * * * sh /cleanup/cleanup.sh > /proc/1/fd/1 2>&1' | crontab - &&
           exec crond -f -d 8"
```

Change `TZ` to your time zone and the cron expression (`minute hour day month weekday`) if you want another time. The
container installs `curl` and `jq` at every start, so it needs internet access when it starts.

Start it:

```bash
docker compose up -d agrosmart-cleanup
```

### Checking the job

Run the job once, without waiting for the night:

```bash
docker exec agrosmart-cleanup sh /cleanup/cleanup.sh
```

The output is the response of the server, and the server log shows `Inactive agrosmart cleanup done` with the counts.
After the scheduled run, the same line appears in the container log:

```bash
docker logs agrosmart-cleanup
```

When the lists in dry run look right, set `INACTIVE_CLEANUP_DRY_RUN=false` in the server `.env` and recreate the server
container: from the next run, the cleanup deletes for real.

### Without Docker

The same script works with the cron of the host. Put `cleanup.sh` and `cleanup.env` in a folder of your choice, set
`SERVER_URL=http://localhost:3000` in `cleanup.env`, install `curl` and `jq`, and add a line with `crontab -e`:

```text
0 3 * * * sh /path/to/cleanup/cleanup.sh >> /path/to/cleanup/cleanup.log 2>&1
```

## Troubleshooting

| Symptom                                                             | Likely cause                                                                                                                                  |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `curl: (22) The requested URL returned error: 401`                  | Wrong `CLEANUP_USER` or `CLEANUP_PASSWORD` in `cleanup.env`                                                                                   |
| `curl: (22) The requested URL returned error: 403`                  | The user has no `DELETE_INACTIVE` permission: grant it as shown in **Creating the cleanup user**                                              |
| `curl: (6) Could not resolve host: agromate-server`                 | The cleanup container is not in the same Compose stack as the server, or the server service has another name: fix `SERVER_URL`                |
| `curl: (22) ... error: 500`                                         | Usually InfluxDB is not reachable or `INFLUX_BUCKET` is wrong: see the server log (`module: "inactive-cleanup"`)                              |
| `"dryRun": true` although you want the real cleanup                 | `INACTIVE_CLEANUP_DRY_RUN` is still `true`, or the server container was not recreated after changing `.env`                                   |
| An Agrosmart that is clearly offline is never deleted               | It has no data in the retention of the bucket, see the note about the retention above                                                         |
| Nothing in `docker logs agrosmart-cleanup` after the scheduled time | Check the time zone (`TZ`) and the cron expression; run the job by hand to see its errors                                                     |
| Warnings not received                                               | [Push notifications](/docs?article=push_notifications) are not configured, or the owner is not logged in on any phone: look at the server log |
