# Update the package list
sudo apt update

# Install tools needed for secure downloads
sudo apt install ca-certificates curl

# Create a folder for repository keys
sudo install -m 0755 -d /etc/apt/keyrings

# Download Docker's official GPG key
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

# Allow all users to read the key
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker's repository
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# Reload the package list with the new repository
sudo apt update

# Install Docker and its plugins
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Check that Docker is running (press q to exit)
sudo systemctl status docker

# Run a test container
sudo docker run hello-world

# Use Docker without sudo (log out and back in afterwards)
sudo usermod -aG docker $USER
