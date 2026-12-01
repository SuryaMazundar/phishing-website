
# phishing-website (Please note that this is simply a simulation website for a class project)

## 1. Create a Virtual Environment

Linux/mac:
```bash
python3 -m venv .venv
source .venv/bin/activate
```
PowerShell:
```bash
python3 -m venv .venv
.venv\Scripts\Activate.ps1
```

## 2. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## 3. Set Up HTTPS Certificate

Install `mkcert` and required tools:

Linux/Mac:
```bash
sudo apt update
sudo apt install -y libnss3-tools curl
curl -JLO "https://dl.filippo.io/mkcert/latest?for=linux/amd64"
chmod +x mkcert-v*-linux-amd64
sudo mv mkcert-v*-linux-amd64 /usr/local/bin/mkcert
```

Windows PowerShell:
```powershell
winget install FiloSottile.mkcert
```
Restart PowerShell

Install the local certificate authority:

```bash
mkcert -install
```

Create a certificate directory:

Linux/Mac:
```bash
mkdir -p certs
```

Windows PowerShell:
```powershell
mkdir certs -Force
```

Generate the localhost certificate and private key:

Linux/Mac:
```bash
mkcert -key-file certs/localhost-key.pem \
       -cert-file certs/localhost.pem \
       localhost 127.0.0.1
```

Windows PowerShell:
```powershell
mkcert -key-file certs/localhost-key.pem -cert-file certs/localhost.pem localhost 127.0.0.1
```
Do not commit your private certificate key or root CA key

## 4. Run the Application

```bash
python app.py
```

The application runs locally at:
*HTTP:* http://127.0.0.1:5000
*HTTPS (if certificates are configured):* https://localhost:5000
