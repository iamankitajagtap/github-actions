# python-app

A responsive HarshalTechOps landing page built with Flask, semantic HTML, and
custom CSS. The interface has no JavaScript or frontend build step.

## Setup and test (Windows)

1. Create and activate a virtual environment:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Run the tests:

   ```powershell
   py -m unittest discover -s tests
   ```

## Run the app

On Windows, run the Flask development server:

```powershell
py app.py
```

Open <http://127.0.0.1:5000/>. The default port is `5000`; set `PORT` to
override it.

On Linux, `python app.py` starts Gunicorn. You can also start it directly:

```sh
gunicorn --bind "0.0.0.0:${PORT:-5000}" app:app
```

Use either command as the production start command. Gunicorn does not support
Windows, so use `py app.py` there for local development.

## Deploy to AWS EC2 with GitHub Actions

This workflow deploys the app to an Ubuntu EC2 instance whenever you push to
`main`.

1. Launch an Ubuntu EC2 instance. Allow inbound SSH (port `22`, restricted to
   your IP) and app traffic on port `5000` in its security group.
2. Connect to the instance and install Python's virtual-environment support:

   ```sh
   sudo apt update
   sudo apt install -y python3-venv
   mkdir -p ~/python-app
   ```

3. Create a systemd service on the instance:

   ```sh
   sudo tee /etc/systemd/system/python-app.service > /dev/null <<'EOF'
   [Unit]
   Description=Python app
   After=network.target

   [Service]
   User=ubuntu
   WorkingDirectory=/home/ubuntu/python-app
   ExecStart=/home/ubuntu/python-app/.venv/bin/gunicorn --bind 0.0.0.0:5000 app:app
   Restart=always

   [Install]
   WantedBy=multi-user.target
   EOF
   sudo systemctl daemon-reload
   sudo systemctl enable python-app
   ```

   If your EC2 login user is not `ubuntu`, update `User` and both `/home/ubuntu`
   paths to match it.
4. In your GitHub repository, open **Settings → Secrets and variables →
   Actions** and add these repository secrets:

   - `EC2_HOST`: the instance's public IP or DNS name.
   - `EC2_USER`: the SSH user (usually `ubuntu`).
   - `EC2_SSH_KEY`: the private SSH key for that user.
   - `EC2_KNOWN_HOSTS`: the instance's SSH host key. Get it with
     
   - Update your EC2_KNOWN_HOSTS secret (Recommended)

### Run the following command from your local terminal using the exact same IP or domain stored in EC2_HOST:
bash
   -  `ssh-keyscan -H <YOUR_EC2_HOST>`:
Use code with caution.
   -  1. Copy the entire output (all lines returned for ssh-ed25519, ecdsa-sha2-nistp256, and ssh-rsa).
   -     2. Go to your GitHub repository Settings > Secrets and variables > Actions.
   -  5. Push to `main`. GitHub Actions runs the tests, uploads the app, installs
   dependencies, and restarts the service.

Open `http://<EC2_PUBLIC_IP>:5000` to view the app. Check deployment logs with
`sudo journalctl -u python-app -f`.
