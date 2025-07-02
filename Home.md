 # New Relic Node.js Agent Installation & Setup Guide

---

## Overview

Step-by-step how to install and configure the New Relic Node.js agent to enable monitoring for Node.js applications.

---

## Terminologies

### App Entry Point

* Main JavaScript file (e.g., `index.js`, `server.js`) used to start your Node.js app.
* Usually run with `node` or `pm2` (e.g., `node index.js`).

### Project Root

* Top-level folder of your Node.js application containing key files (`package.json`, `node_modules`, `newrelic.js`).
* Directory where you run npm commands like `npm install`.

### Location for New Relic Package

* Installed in your project under `node_modules` after running `npm install newrelic`.

### Identify App Entry Point (if unknown)

* Check `package.json` `"main"` or `"start"` scripts.
* Use `grep` to find server startup scripts, for example:

  ```bash
  grep -ril 'listen(' ./src
  ```
* If using `pm2`, check running processes:

  ```bash
  pm2 list
  pm2 info <process-name>
  ```

### Where to keep `newrelic.js`

* Store the `newrelic.js` configuration file in the project root (same folder as `package.json`).

---

## Step-by-Step Installation

### 1. Navigate to Project Root

```bash
cd /path/to/project-root
```

### 2. Install New Relic Node.js Agent

```bash
npm install newrelic --save
```

### 3. Copy Default `newrelic.js` Configuration

```bash
cp ./node_modules/newrelic/newrelic.js ./newrelic.js
```

### 4. Configure `newrelic.js`

Edit `newrelic.js` to set your application name and license key.

Example configuration:

```js
exports.config = {
  app_name: ['Your Application Name'],
  license_key: 'YOUR_NEW_RELIC_LICENSE_KEY',
  host: 'collector.eu01.nr-data.net', // Use your region's collector URL
  logging: {
    level: 'info'
  }
};
```

### 5. Start Your App with New Relic Monitoring using pm2

#### Example Command

```bash
NODE_OPTIONS='-r newrelic' NEW_RELIC_HOME=~/path/to/project-root pm2 start --name process-name /path/to/app-entry-file.js
```

#### Real-world Example

```bash
NEXT_PUBLIC_FE_ENV=production NODE_OPTIONS='-r newrelic' NEW_RELIC_HOME=~/api/production pm2 start --name process-name /home/georgi/api/production/build/index.js
```

---

## Manage Application with pm2

* List processes:

  ```bash
  pm2 list
  ```
* Detailed info:

  ```bash
  pm2 info process-name
  ```
* Save pm2 config (for auto-start on reboot):

  ```bash
  pm2 save
  ```
* View logs:

  ```bash
  pm2 logs process-name
  ```
* Stop process:

  ```bash
  pm2 stop process-name
  ```
* Delete process:

  ```bash
  pm2 delete process-name
  ```

---

## Check pm2 Logs Manually

```bash
cd ~/.pm2/logs
tail -F app-name-out.log
```

---

## Verify Monitoring Data

* Log in to your New Relic dashboard.
* Find your app by the name configured in `newrelic.js`.
* Wait a few minutes for data to appear.

---

## Important Paths (Example)

| Item            | Path                                         |
| --------------- | -------------------------------------------- |
| Project root    | `/home/georgi/api/production`                |
| `newrelic.js`   | `/home/georgi/api/production/newrelic.js`    |
| App entry point | `/home/georgi/api/production/build/index.js` |
| Node modules    | `/home/georgi/api/production/node_modules`   |
| PM2 logs        | `~/.pm2/logs/`                               |
