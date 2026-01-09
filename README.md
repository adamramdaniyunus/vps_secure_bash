# HOW TO USE


```bash
#!/bin/bash
set -e

# Configurations 
# You can change the values below to match your setup
WG_INTERFACE="wg0"
WG_PORT=51820

VPN_SERVER_IP="10.10.0.1"
VPN_CLIENT_IP="10.10.0.100"
VPN_CIDR="/24"


EXPRESS_PORT=3002
LARAVEL_PORT=80
DATABASE_PORT=3306

WG_DIR="/etc/wireguard"
SERVER_WG_PRIVATE_KEY="$WG_PRIVATE_KEY/private.key"
SERVER_WG_PUBLIC_KEY="$WG_PRIVATE_KEY/public.key"

# End of Configurations

# Check Root User
if [ "$(id -u)" != "0" ]; then
    echo "This script must be run as root" >&2
    exit 1
fi


echo "-- Secure VPS Setup (WireGuard + UFW) --"

# Update System
echo "Updating system packages..."

apt update && apt upgrade -y

# Install Dependencies
echo "Installing dependencies..."

apt install -y wireguard ufw qrencode

# Generate Keys
echo "Generating WireGuard keys..."

umask 077
wg genkey | tee $SERVER_WG_PRIVATE_KEY | wg pubkey > $SERVER_WG_PUBLIC_KEY

SERVER_WG_PRIVATE_KEY=$(cat "$SERVER_WG_PRIVATE_KEY")
SERVER_WG_PUBLIC_KEY=$(cat "$SERVER_WG_PUBLIC_KEY")


# Client Keys
echo "Generating Client keys..."
CLIENT_PRIVATE_KEY=$(wg genkey)
CLIENT_PUBLIC_KEY=$(echo "$CLIENT_PRIVATE_KEY" | wg pubkey)

# Create WG Config
echo "Creating WireGuard configuration..."

cat > "$WG_DIR/$WG_INTERFACE.conf" <<EOF
[Interface]
Address = $VPN_CLIENT_IP$VPN_CIDR
PrivateKey = $CLIENT_PRIVATE_KEY
ListenPort = $WG_PORT

[Peer]
PublicKey = $SERVER_WG_PUBLIC_KEY
AllowedIPs = ${VPN_CLIENT_IP}/32
Endpoint = $VPN_SERVER_IP:$WG_PORT
PersistentKeepalive = 25
EOF

chmod 600 $WG_DIR/$WG_INTERFACE.conf

# Start wireguard
echo "Starting WireGuard..."

systemctl enable wg-quick@${WG_INTERFACE}
systemctl restart wg-quick@${WG_INTERFACE}

sleep 2
ip a show ${WG_INTERFACE} || {
  echo "WireGuard failed to start"
  exit 1
}

# Firewall Configuration
echo "Configuring firewall..."

ufw --force reset

ufw default deny incoming
ufw default allow outgoing

# WireGuard
ufw allow ${WG_PORT}/udp

# SSH via VPN only
ufw allow in on ${WG_INTERFACE} to any port 22

# Web & API & Database
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow ${EXPRESS_PORT}/tcp
ufw allow ${DATABASE_PORT}/tcp

# Block public SSH
ufw deny 22

# Enable firewall
ufw --force enable


# Output
echo
echo "WireGuard configuration file created at $WG_DIR/$WG_INTERFACE.conf"
echo "Client private key: $CLIENT_PRIVATE_KEY"

cat <<EOF
    [Interface]
    PrivateKey = $CLIENT_PRIVATE_KEY
    Address = $VPN_CLIENT_IP$VPN_CIDR
    DNS = 1.1.1.1

    [Peer]
    PublicKey = $SERVER_WG_PUBLIC_KEY
    Endpoint = $VPN_SERVER_IP:$WG_PORT
    AllowedIPs = ${VPN_CLIENT_IP}/32
    PersistentKeepalive = 25
EOF

echo "Client QR Code:"
    qrencode -t ansiutf8 <<EOF
    [Interface]
    PrivateKey = ${CLIENT_PRIVATE_KEY}
    Address = ${VPN_CLIENT_IP}${VPN_CIDR}
    DNS = 1.1.1.1

    [Peer]
    PublicKey = ${SERVER_PUBLIC_KEY}
    Endpoint = ${VPN_SERVER_IP}:${WG_PORT}
    AllowedIPs = ${VPN_SERVER_IP}/32
    PersistentKeepalive = 25
EOF

echo
echo "Done!"
echo "Test SSH via private IP:"
echo "ssh root@${VPN_CLIENT_IP}"
echo "Public SSH should now be blocked"

```

```bash
chmod +x vps_secure.sh
sudo ./vps_secure.sh
```

### THEN

1. Copy **client config** ke WireGuard (Mac / Mobile)
2. Change `YOUR_VPS_PUBLIC_IP`
3. Activate VPN
4. Test:

```bash
ssh root@10.10.0.1
```

### LICENSE

free to use dude :)