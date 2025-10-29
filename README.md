
# Installing Gemini CLI on Ubuntu 24.04 (LXC/Proxmox)

This guide provides a step-by-step process for setting up the necessary prerequisites and installing the official `@google/gemini-cli` on a clean Ubuntu 24.04 LXC container.

## Prerequisites

| Requirement | Details | Command to Verify |
| :--- | :--- | :--- |
| **Operating System** | Ubuntu 24.04 LTS (LXC Container) | `lsb_release -a` |
| **Node.js** | Version **20** or higher is **required** | `node -v` |
| **Google Account** | Required for the free OAuth sign-in authentication. | N/A |

-----

## Step 1: Initialize and Update the LXC Container

Begin by logging into your new Ubuntu 24.04 LXC container.

```bash
# Update package lists and upgrade any pre-installed packages
sudo apt update && sudo apt upgrade -y

# Install essential dependencies for building and managing Node.js
sudo apt install curl git build-essential -y
```

## Step 2: Install Node Version Manager (NVM)

**NVM** is the recommended way to install and manage Node.js, as it prevents conflicts with system packages and allows you to easily switch versions.

### 2.1 Download and Run the NVM Install Script

```bash
# Download and execute the official NVM install script
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
```

### 2.2 Source NVM

After installation, you need to load NVM into your current shell session.

```bash
# Source the profile file to enable nvm (use the path from the script output, usually ~/.bashrc)
source ~/.bashrc

# Optional: Verify NVM installation
nvm --version
```

## Step 3: Install Node.js (Version 20 LTS)

Use NVM to install the latest Long-Term Support (LTS) version, which meets the Gemini CLI's Node.js 20+ requirement.

```bash
# Install the latest LTS version (currently Node.js 20)
nvm install 20

# Set the newly installed version as the default
nvm alias default 20

# Verify that the required version is active
node -v
# Expected output: v20.x.x
```

## Step 4: Install the Gemini CLI

With Node.js 20+ successfully installed and configured, you can now install the Gemini CLI globally using `npm`.

```bash
# Install the Gemini CLI globally
npm install -g @google/gemini-cli
```

## Step 5: Launch and Authenticate Gemini CLI

The first time you run `gemini`, it will guide you through the initial setup and authentication process.

```bash
# Start the Gemini CLI
gemini
```

### Authentication Flow

1.  **Theme Selection:** Use the arrow keys to choose your preferred terminal theme and press **Enter**.
2.  **Authentication Method:** Choose **Login with Google (OAuth)**. This is the simplest option and grants access to the free tier (60 requests/min, 1,000 requests/day, using Gemini 2.5 Pro).
3.  **Browser Login:** The CLI will display a link. You will need to copy this link and paste it into a **browser on your local machine** (outside the LXC container) to complete the Google sign-in process.
4.  **Completion:** Once authenticated in the browser, the Gemini CLI in your LXC terminal will automatically detect the successful sign-in, and the interactive session will begin.

<!-- end list -->

```text
gemini> # You are now ready to use the Gemini CLI!
```

-----

The video [How to Install & Use Gemini CLI + MCP: A Step-by-Step Tutorial](https://www.youtube.com/watch?v=we2HwLyKYEg) provides a visual walkthrough of the final steps of installing and using the Gemini CLI, including the authentication process.
http://googleusercontent.com/youtube_content/1
