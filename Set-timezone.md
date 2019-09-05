Get the current date

    date

Get the current date in universal time (UTC)

    date -u

List available timezones

    ls /usr/sbin/zoneinfo/

Change the timezone

    unlink /etc/localtime
    ln -s /usr/sbin/zoneinfo/Amsterdam /etc/localtime