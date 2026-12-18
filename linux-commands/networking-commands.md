# Linux Networking Commands

## Project: AWS EC2 Linux Web Server Deployment

### 1. ip addr

**Purpose:** Displays IP addresses and network interfaces.

```bash
ip addr
```

### 2. ip route

**Purpose:** Displays the routing table.

```bash
ip route
```

### 3. ping

**Purpose:** Tests network connectivity.

```bash
ping -c 4 google.com
```

### 4. nslookup

**Purpose:** Checks DNS resolution.

```bash
nslookup google.com
```

### 5. ss -tulnp

**Purpose:** Displays listening TCP and UDP ports.

```bash
sudo ss -tulnp
```

### 6. curl

**Purpose:** Tests HTTP connectivity.

```bash
curl -I http://localhost
```

### 7. hostname

**Purpose:** Displays the system hostname.

```bash
hostname
```

### 8. systemctl

**Purpose:** Checks the Nginx service status.

```bash
sudo systemctl status nginx
```

## Learning Outcomes

- Learned Linux networking commands.
- Understood IP configuration.
- Practiced DNS lookup.
- Tested network connectivity.
- Checked listening ports.
- Verified web server status.

