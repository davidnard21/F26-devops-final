# Ansible deployment

Run Ansible from your control machine (for example, your laptop). Edit `inventory.ini` to identify the target server:

```ini
[app_servers]
server ansible_host=<target-IP> ansible_user=<target-USER>
```

Replace the IP and user as needed. The IP can be a Tailscale address; the control machine must be able to SSH to it. The `app_servers` group matches the host group in `deploy.yml`. If necessary, add `ansible_ssh_private_key_file=~/.ssh/my-key` to the server line.

The current playbook uses only `ansible.builtin` modules, which come with Ansible; no additional collections are required. Test the connection and run the playbook from this directory:

```bash
ansible -i inventory.ini app_servers -m ping
ansible-playbook -i inventory.ini deploy.yml
```

If your SSH user needs a sudo password, add `--ask-become-pass` to the playbook command. The target needs access to the repository, and its selected branch must contain the Dockerfile.

# How to Build and Run
Once the repo has been cloned run the following commands.

First we will build the image
```bash
docker build -t url-shortener .
```

Then run the image in a container
```bash
docker run -d --name url-shortener -p 3000:3000 url-shortener
```

# How to Execute with Ansible
Once all the steps above are running without errors or warnings, move on to using the ansible playbook.
Use the following commands from your control machine. 

```bash
ansible-playbook -i inventory.ini deploy.yml
```

The command may require sudo depending on your machine.

# Verify
Now that everything has been setup and ran, use the following commands to verify the website is live and functioning.
These commands will need to be ran from the target machine directly, not the control machine.

Ensure the site is serving content.
```bash
curl -i http://localhost:3000/
```

You should recieve a 'HTTP 200 OK' and then a lot of html of your sites frontend. This is good.

Next, verify the functionality of the site by giving it a url to shorten.
```bash
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'
```

You should recieve a repsonse of a shortened url. This is also very good.
Here are few more commands to run to ensure proper functionality of the site.

```bash
# test proper handling of duplicates
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'

# test proper handling of redirects
curl -i -X POST http://localhost:3000/api/a3f291

# test proper handling of invalid input
curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://not-a-url"}'
```

# Yay!
Congrats you have deployed a working web application using ansible!