# BugHunter Setup - Kali Linux 4GB RAM ($0)

## What you need
- Kali Linux (VM or live)
- 4 GB RAM minimum
- Internet connection
- A free Groq API key

## Step 1: Get your Groq API key
1. Go to https://console.groq.com
2. Sign up (free, no credit card)
3. Go to "API Keys" section
4. Click "Create API Key"
5. Copy the key (starts with `gsk_`)
6. Keep it safe - you will need it in Step 6

## Step 2: Install security tools
```bash
sudo apt update
sudo apt install -y subfinder nuclei katana ffuf nmap dalfox dnsx golang getallurls
```

## Step 3: Install httpx (not in apt)
```bash
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
sudo cp $(go env GOPATH)/bin/httpx /usr/local/bin/
```

## Step 4: Install BugHunter
```bash
git clone https://github.com/Awarexone/Agentic-Bug-Hunter.git
cd Agentic-Bug-Hunter
chmod +x install.sh && ./install.sh --agent standalone
```

## Step 5: Install Python dependency
```bash
pip3 install requests --break-system-packages
```

## Step 6: Set your Groq API key
```bash
echo 'export GROQ_API_KEY="paste-your-gsk-key-here"' >> ~/.bashrc
source ~/.bashrc
```

Replace `paste-your-gsk-key-here` with your actual key from Step 1.

## Step 7: Configure BugHunter
```bash
bughunter setup
```
When it asks, type `2` (for Groq).

## Step 8: Test
```bash
bughunter chat
```
Type "hello" - if it replies, you are done.

## Step 9: Use it
```bash
bughunter recon target.com    # find subdomains and URLs
bughunter hunt target.com     # full scan + AI analysis
bughunter validate "finding"  # check if a bug is real
```

## Troubleshooting
- **401 error:** your API key is wrong, re-copy it from console.groq.com
- **"command not found":** run `source ~/.bashrc`
- **Shell errors (shopt, complete):** run `chsh -s /bin/bash` then log out and back in
