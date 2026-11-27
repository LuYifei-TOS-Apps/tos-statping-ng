# Statping-ng on TOS privacy policy

The NAS administrator operates the instance and controls accounts, monitoring targets, public status details, logs, and backups.

## Processing and storage

The app stores monitoring targets, service names, checks and response timing, incidents, settings, protected credentials, and user records. A status page can reveal service labels and availability to its viewers. The TOS app data directory mounted at `/app` holds SQLite data, configuration, generated setup credentials and logs. Log records can include addresses, request paths, and monitoring errors.

## Sharing and external services

Statping-ng sends checks to operator-selected target services. These requests may include the configured paths, headers or authentication values. The package starts without external sample monitors. Optional notification integrations can send service status, target details, and incident timing to configured destinations. Package installation and updates can contact the TOS platform, GitHub Releases, and GitHub Container Registry.

## Retention and data requests

The instance keeps configuration and stored check data until the administrator removes it or the app's retention rules apply. The administrator manages logs, backups, access, correction and deletion requests. Review the TOS data options before uninstalling and separately delete any retained copies as needed.

Keep credentials out of public status messages, use TLS for remote administration and monitor services only with authorization. For package support, omit secrets and private targets from public reports.
