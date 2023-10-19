# Install Dependencies

Install dependencies, starting with [Usage Dependencies](../blob/master/doc/DEPENDENCIES.md#usage-dependencies).  That process isn't universal.  For Linux environments, most of them can be installed using the OS package manager (e.g., `zypper` in openSUSE):

```bash
# Also, go ahead (heh) and get the Go and Make dependencies that the deployx plugin needs below
sudo zypper install bash docker docker-compose git-core openssl go make
```
> [!NOTE]
> Package names may vary slightly across different OS/distributions.

> [!IMPORTANT]
> Depending on your system, you may need add your user (and/or others) to the `docker` user group.                                                                  

After Docker is installed, you can install a required, custom Docker plugin: [deployx](https://github.com/aaraney/deployx).  That repo provides its own instructions, but it will likely look something like this:

```bash
# Move to an appropriate development directory in which to clone the plugin repo
cd <dev_dir>
 
# Clone the repo and move to it
git clone https://github.com/aaraney/deployx.git && cd deployx

# Build and install the plugin for your user
make build && make install
```

Then install the OS-level [Development Dependencies](../blob/master/doc/DEPENDENCIES.md#development-dependencies) (technically only strictly required if doing development).  As with **Usage Dependencies**, this isn't universally described, but the OS-level dependencies can usually be handled on a Linux machine with a command *similar* to:

```bash
sudo zypper install python311 python311-devel python311-pip gcc-c++
```

> [!NOTE]
> If you are not using a Python virtual environment, you could [proceed with installing Python dependencies](#installing-project-requirement-python-packages) now in the global environment.  We don't suggest this, though, so we'll wait for that step until after the repo directory is cloned and we have our `venv/` directory.

# Get the DMOD Source Code
Now we clone the DMOD repo to a local directory:

```bash
# Replace <repo_url> with that of either a fork or the main upstream repo (https://github.com/NOAA-OWP/DMOD.git).
# Likewise, replace <repo_local_dir> with the local destination directory, which does not need to already exist.
git clone <repo_url> <repo_local_dir>

# Then enter the repo dir (remaining examples assume running from this directory, unless otherwise noted)
cd <repo_local_dir>
```

### Installing Project Requirement Python Packages
While not strictly required, it is highly suggested you [create a virtual environment for Python](../blob/master/INSTALL.md#using-a-virtual-environment) after the Python development dependency is installed.  The rest of this walkthrough assumes this was done.  Once that is done, a helper script is available to update or install the Python packages as needed within the virtual environment.

> [!IMPORTANT]
> If necessary, replace the `python` command below with either `python3`, `python311`, etc., depending on the version you need and how things are installed on your system.

```bash
# A reminder: this is assumed to be run from within DMOD repo directory
python -m venv venv

# Make sure to use '-D' to install just project requirements
./scripts/update_package.sh -D
```

# Configure the Deployment Environment

[Create a DMOD environment config file](../blob/master/INSTALL.md#local-environment-config) named `.env` and put within it your desired configuration.  The [example environment config](../blob/master/example.env), which you can copy to use as a template, contains helpful information on what things are and what is needed, along with reasonable defaults when possible.

```bash
# An optional step to start from the template; otherwise just create the file
cp example.env .env

# Feel free to use your own editor
vim .env
```

Note that if any required items are left unconfigured, DMOD utilities should exit with error when they encounter a missing part of the config.  Generally, they also provide an error message point you in the direction of the missing item.

# Create Self-Signed SSL Certs

Next, [create the necessary self-signed certificates](../blob/master/INSTALL.md#local-ssl-certs) for a deployment.  You can do this differently, but when done as below, it minimizes the necessary explicit configuration adjustments required in the `.env` file.

```bash
# Set or confirm value of 'DMOD_SSL_DIR' within .env config as '<repo_local_dir>/ssl' (using the full path)
vim .env

### Note: replace "yourEmail@email.com" with some valid, applicable email address for the deployment

# Create directories and certs for main services first (some of these set up intended for future use)
for srv in data partitioner request scheduler evaluation subset; do
    mkdir -p ssl/${srv}service && ./scripts/gen_cert.sh -d ssl/${srv}service -host ${srv}-service -email "yourEmail@email.com"
    

# Then do local testing certs
mkdir ssl/local && ./scripts/gen_cert.sh -d ssl/local -host localhost -email "yourEmail@email.com"

# Then do special certs for minio stack
<TODO: fill in later>
```

# TODO: fill in section on creating certs for minio stack

# TODO: Deploy Registry Stack

# TODO: Deploy Object Store Stack

# TODO: Build Docker Images

# TODO: Deploy main stack

# TODO: Deploy GUI stack


