COMMANDS FROM prometheus_grafana_lab.docx
==========================================

# SIMPLE LAB SETUP
# =================

# Step 1: Create Sample Python Metrics Application
# -------------------------------------------------

# Install Python and pip
sudo apt update
sudo apt install python3-pip -y

# Install Prometheus Client
pip3 install prometheus_client

# Create the app file
nano app.py

# Run the application
python3 app.py

# Step 2: Configure Prometheus
# -----------------------------

# Edit prometheus.yml and add scrape config for python-app
# Then restart Prometheus
sudo systemctl restart prometheus


# FULL 4-MACHINE SETUP
# ====================

# STEP 2: Setup Docker (on Docker Machine)
# -----------------------------------------

sudo su
apt-get update -y
apt install docker.io -y
service docker start

# Create containers
docker run -dit --name c01 ubuntu
docker run -dit --name c02 ubuntu

# Verify
docker ps -a

# STEP 3: Enable Docker Metrics (on Docker Machine)
# --------------------------------------------------

vi /etc/docker/daemon.json

# Add the following content:
# {
#   "metrics-addr": "0.0.0.0:9323",
#   "experimental": true
# }

# Restart Docker
service docker restart

# STEP 4: Install Prometheus (on Prometheus Machine)
# ---------------------------------------------------

sudo su
wget https://github.com/prometheus/prometheus/releases/download/v2.53.2/prometheus-2.53.2.linux-amd64.tar.gz
tar -zxvf prometheus-2.53.2.linux-amd64.tar.gz
cd prometheus-2.53.2.linux-amd64

# STEP 5: Configure Prometheus (on Prometheus Machine)
# -----------------------------------------------------

nano /opt/prometheus/prometheus.yml

# Add scrape configs for prometheus, docker, and python-app targets

sudo systemctl restart prometheus

# STEP 6: Run Prometheus (on Prometheus Machine)
# -----------------------------------------------

cd /opt/prometheus
./prometheus

# STEP 7: Setup Python App (on Python App Machine)
# -------------------------------------------------

sudo su
apt update
apt install python3-pip -y
python3 -m venv myenv
source myenv/bin/activate
pip install prometheus_client

# STEP 8: Create Application (on Python App Machine)
# ---------------------------------------------------

nano app.py

# Paste the Python application code

# STEP 9: Run Python App (on Python App Machine)
# -----------------------------------------------

python3 app.py

# STEP 11: Install Grafana (on Grafana Machine)
# ----------------------------------------------

sudo su
wget https://dl.grafana.com/enterprise/release/grafana-enterprise-11.1.4.linux-amd64.tar.gz
tar -zxvf grafana-enterprise-11.1.4.linux-amd64.tar.gz
cd grafana-11.1.4
./bin/grafana-server

# STEP 13: Create Dashboard Queries
# ----------------------------------

# Query for Request Rate panel:
rate(http_requests_total[1m])

# Query for Temperature panel:
room_temperature
