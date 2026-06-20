# The Raspberry Pi Castle: Pi-hole Configuration & DIY Projects Guide

Welcome to your guide! We will turn your Raspberry Pi (models 3, 4, or 5) into a secure, ad-blocking castle. We'll start by flashing a lightweight Linux operating system, installing **Pi-hole (the Smart Gatekeeper)**, and then configuring the four other helpers to live alongside him.

---

## Part 0: Installing the Foundation (Linux OS & Pi-hole)

Before we can configure our castle, we need to lay down the foundation. We will install **Raspberry Pi OS Lite** (the official, lightweight Linux distribution optimized for the Pi) and then run the **Pi-hole** installer.

> [!NOTE]
> **What about "Linux Lite"?**
> While *Linux Lite* is a popular lightweight operating system for standard desktop PCs, the official and most stable lightweight Linux OS for your Raspberry Pi is **Raspberry Pi OS Lite**. This guide uses it to ensure maximum performance and compatibility.

### 1. Flash the Linux OS to your SD Card
We will use the official Raspberry Pi Imager to write the OS to your microSD card and pre-configure our network settings.

1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your computer.
2. Insert your microSD card into your computer's card reader.
3. Open Raspberry Pi Imager and configure the following:
   - **Raspberry Pi Device**: Select your model (e.g., *Raspberry Pi 3, 4, or 5*).
   - **Operating System**: Click *Choose OS* -> *Raspberry Pi OS (Other)* -> **Raspberry Pi OS Lite (64-bit or 32-bit)**.
   - **Storage**: Select your microSD card.
4. Click **Next**.
5. When prompted to apply OS customization settings, click **Edit Settings**:
   - **General Tab**: Set your hostname (e.g., `raspberrypi`), set a username and password (you will need this to log in), and configure your wireless LAN if you aren't using an Ethernet cable.
   - **Services Tab**: Check **Enable SSH** and select *Use password authentication*.
   - Click **Save**, then click **Yes** to apply the settings and begin writing to the SD card.

### 2. Boot Your Raspberry Pi and Connect
1. Safely eject the microSD card from your computer and insert it into your Raspberry Pi.
2. Connect the Pi to your router using an **Ethernet cable** (highly recommended for DNS servers) or let it boot onto the Wi-Fi you configured.
3. Connect the power cable to boot the Pi. Give it 1–2 minutes to complete its first boot.
4. Open your terminal (macOS/Linux) or Command Prompt/PowerShell (Windows) and SSH into the Pi:
   ```bash
   ssh username@raspberrypi.local
   ```
   *(Replace `username` with the username you set in the Imager. If `raspberrypi.local` doesn't resolve, check your router's admin page to find the Pi's IP address and run `ssh username@<IP_ADDRESS>`.)*
5. Enter the password you created during the flashing step.

### 3. Install Pi-hole (The Gatekeeper)
Now that you are logged into your Raspberry Pi via SSH, run the official one-liner script to download and install Pi-hole:

```bash
curl -sSL https://install.pi-hole.net | bash
```

1. The installer will open a blue-and-red setup wizard in your terminal.
2. Press **Enter** to accept the initial prompts (explaining that it needs a static IP).
3. Select an upstream DNS provider (e.g., **Cloudflare** or **Google**). Don't worry about this too much, as we will configure our own local helper (*Unbound*) to handle this later in Part 2.
4. Choose the default blocklists.
5. Select **Yes** to install the Web Admin Interface.
6. Select **Yes** to install the web server (`lighttpd`) and required PHP modules.
7. Choose to enable query logging (recommended so you can see what is being blocked).
8. Once the installation finishes, the screen will display your **IPv4 address** and a **Web Interface Password**. 
   > [!IMPORTANT]
   > Write down the **Web Interface Password** exactly as shown! You will need it to log into your dashboard.

*(Optional)* If you want to change the auto-generated password to something easier to remember, run this command in your SSH terminal:
```bash
pihole -a -p
```

Now you are ready to configure the rest of your castle!

---


## Part 1: Configuring Your Fresh Pi-hole (The Smart Gatekeeper)

You have just installed Pi-hole, but right now he is standing at the gate with no instructions. Let's get him configured!

### 1. Give Your Pi-hole a Permanent Address (Static IP)
If your router changes the Pi's IP address, your devices won't know where to send their DNS requests.
1. Log into your router's admin page (usually `http://192.168.1.1` or `http://192.168.0.1`).
2. Look for **DHCP Server** or **Address Reservation**.
3. Find your Raspberry Pi in the list and click **Reserve IP** or **Static IP** so it always gets the same address (e.g., `192.168.1.100`).

### 2. Tell the Router to Use the Gatekeeper (DNS Setup)
We need to tell all the devices in your house (phones, TVs, computers) to ask Pi-hole before loading any website.
1. On your router's admin page, look for **DNS Settings** (usually under LAN or WAN settings).
2. Change the **Primary DNS Server** to your Raspberry Pi's IP address.
3. Leave the Secondary DNS blank (or set it to your Pi's IP too). 
4. Save the settings. 
*Note: You may need to disconnect and reconnect your devices to the Wi-Fi for them to notice the change.*

> [!TIP]
> **What if my router won't let me change DNS? (The DHCP Trick)**
> Some internet routers block you from changing DNS. If yours does:
> 1. Go to your Pi-hole dashboard (`http://<your-pi-ip>/admin`).
> 2. Go to **Settings** -> **DHCP**.
> 3. Check **DHCP server enabled**.
> 4. Go to your router's admin page and **Disable DHCP**. Now, Pi-hole will hand out IP addresses to your network and automatically configure the DNS for you!

### 3. Give the Gatekeeper a Bigger Fly-Swatter (Adlists)
By default, Pi-hole blocks standard ads, but we can make him block much more (like tracking scripts and telemetry).
1. Go to your Pi-hole dashboard.
2. Click **Adlists** in the sidebar.
3. Visit [Firebog's Tick Lists](https://firebog.net/) (these are safe, tested lists that won't break normal websites).
4. Copy the URLs of any lists in **green** (like the *AdguardDNS* or *EasyList* mirrors).
5. Paste them into the **Address** box in Pi-hole and click **Add**.
6. Go to **Tools** -> **Gravity** and click **Update** to download the new blocks.

### 4. How to Give a "Golden Ticket" (Whitelisting)
Sometimes, Pi-hole blocks a website or app you actually want to use (like a shopping link or game login).
1. If something breaks, go to **Query Log** in the Pi-hole sidebar.
2. Look for entries in **red** (blocked).
3. If you see the one that broke your website, simply click the green **Whitelist** button next to it. It will never block that site again!

---

## Part 2: Installing Your Other Helpers

Now that the Gatekeeper is happy, let's install the rest of your castle helpers!

---

### Step 1: Meet the Wise Librarian (Unbound)

Instead of asking strangers outside the house (like Google or Cloudflare) where websites are, we will hire a librarian who lives inside the castle.

1. Connect to your Pi using terminal or SSH, then run this command to install the librarian:
   ```bash
   sudo apt update && sudo apt install unbound -y
   ```
2. Give the librarian a private notebook with instructions:
   ```bash
   sudo nano /etc/unbound/unbound.conf.d/pi-hole.conf
   ```
3. Copy and paste this exact configuration block (this tells him to hide in a secret room called port `5335`):
   ```text
   server:
       verbosity: 1
       interface: 127.0.0.1
       port: 5335
       do-ip4: yes
       do-udp: yes
       do-tcp: yes
       do-ip6: no
       prefer-ip6: no
       harden-glue: yes
       harden-dnssec-stripped: yes
       use-caps-for-id: no
       edns-buffer-size: 1232
       prefetch: yes
       num-threads: 1
       so-rcvbuf: 4m
   ```
   *Press `Ctrl + O`, then `Enter` to save, and `Ctrl + X` to exit.*
4. Wake the librarian up to start working:
   ```bash
   sudo systemctl restart unbound
   ```
5. Tell Pi-hole to ask the Librarian:
   * Go to your **Pi-hole Web Dashboard** -> **Settings** -> **DNS**.
   * Uncheck all public upstream DNS boxes (like Google or Cloudflare) on the left.
   * On the right, check **Custom 1 (IPv4)** and type: `127.0.0.1#5335`
   * Click **Save** at the bottom.

---

### Step 2: Set Up the Magic Toy Chests (Docker)

We want to install more helpers, but we don't want them fighting. We will install **Docker**, which keeps our helpers separated inside their own magic toy boxes.

1. Run this command to install Docker:
   ```bash
   curl -sSL https://get.docker.com | sh
   ```
2. Give your Pi user permission to play with the toy boxes without needing root (`sudo`) access:
   ```bash
   sudo usermod -aG docker $USER
   ```
3. Refresh your shell so it recognizes the permission change:
   ```bash
   newgrp docker
   ```

---

### Step 3: Relocate the Gatekeeper's Front Door

Nginx Proxy Manager needs to use the **front door (Port 80)** to direct web traffic. We must move Pi-hole's web interface to the **side door (Port 8080)**.

1. Open the Pi-hole web portal configuration file:
   ```bash
   sudo nano /etc/lighttpd/external.conf
   ```
2. Paste this single line inside to override the port:
   ```text
   server.port := 8080
   ```
   *Press `Ctrl + O`, `Enter` to save, and `Ctrl + X` to exit.*
3. Restart Pi-hole's web engine:
   ```bash
   sudo systemctl restart lighttpd
   ```
   *From now on, you will access your Pi-hole admin dashboard at `http://<your-pi-ip>:8080/admin`.*

---

### Step 4: Bring in the Director (Nginx Proxy Manager) & Watchdog (Uptime Kuma)

Now we will pull two helpers out of Docker: the **Director** (to manage web links) and the **Watchdog** (to watch if anything goes offline).

1. Create a dedicated folder for these toy boxes:
   ```bash
   mkdir ~/my-toys && cd ~/my-toys
   ```
2. Create a setup file:
   ```bash
   nano docker-compose.yml
   ```
3. Copy and paste this exact deployment sheet:
   ```yaml
   version: '3.8'
   services:
     npm:
       image: 'jc21/nginx-proxy-manager:latest'
       container_name: nginx-proxy-manager
       restart: unless-stopped
       ports:
         - '80:80'
         - '81:81'
         - '443:443'
       volumes:
         - ./npm/data:/data
         - ./npm/letsencrypt:/etc/letsencrypt

     kuma:
       image: 'louislam/uptime-kuma:1'
       container_name: uptime-kuma
       restart: unless-stopped
       ports:
         - '3001:3001'
       volumes:
         - ./kuma/data:/app/data
   ```
   *Press `Ctrl + O`, `Enter` to save, and `Ctrl + X` to exit.*
4. Tell Docker to build and run the services in the background:
   ```bash
   docker compose up -d
   ```
* **Nginx Proxy Manager Dashboard:** Open your browser and go to `http://<your-pi-ip>:81`.
  * Default Email: `admin@example.com`
  * Default Password: `changeme`
* **Uptime Kuma Dashboard:** Open your browser and go to `http://<your-pi-ip>:3001` to configure your first monitoring check.

---

### Step 5: Dig the Secret Tunnel (PiVPN/WireGuard)

Let's dig a secret tunnel from your phone back into the castle so you can browse safely and block ads when you are away from home.

1. Start the PiVPN wizard:
   ```bash
   curl -L https://install.pivpn.io | bash
   ```
2. Follow the setup screens:
   * Select **WireGuard** as your VPN protocol.
   * When asked if you want to use your existing Pi-hole as the DNS provider, select **Yes**.
   * Use default settings for everything else.
   * When prompted, allow the installer to reboot the Pi.
3. Once the Pi restarts, connect again and add a device connection key:
   ```bash
   pivpn add
   ```
   *Choose a friendly name like `myphone`.*
4. Generate the QR code for your device:
   ```bash
   pivpn -qr
   ```
5. A large QR code will display in your terminal.
   * Download the **WireGuard** app on your phone.
   * Tap `+` and choose **Scan QR Code**.
   * Scan the QR code, name the connection, and turn it on. You are now inside your secure castle tunnel!
