Fix TLS errors in WSL by trusting the corporate Root CA (SSL inspection) 

Summary 

     Problem: HTTPS inside WSL fails due to corporate SSL inspection. Tools like curl/apt show certificate errors.
     Root cause: WSL’s Linux trust store does not include your company’s interception Root CA, while Windows does.
     Fix: Import the corporate Root CA into WSL and update the Linux CA trust store.
     

Environment 

     Windows 10/11 with WSL2 and systemd enabled (recommended, not strictly required)
     Distro: Ubuntu/Debian
     Corporate proxy/NGFW performing TLS inspection
     

Typical symptoms (example outputs) 

     curl:
    curl https://example.com 
    -> curl: (60) SSL certificate problem: self-signed certificate in certificate chain
     openssl s_client (shows the intercepting CA):
    openssl s_client -connect example.com:443 -servername example.com -brief </dev/null
    -> depth=1 C = DE, O = Thinking Objects GmbH, OU = Security, <ORG_INTERCEPTION_CA_CN>
       verify error:num=19:self-signed certificate in certificate chain
       Verification error: self-signed certificate in certificate chain
     apt:
    sudo apt update
    -> TLS/certificate verification errors (varies by repo)
     

Pre-checks 

     Confirm WSL is up and has network/DNS:
    ping -c2 1.1.1.1
    curl -I http://example.com 
     Confirm inspection by looking at issuer with OpenSSL:
    openssl s_client -connect example.com:443 -servername example.com -brief </dev/null | sed -n '1,8p'
     

Remediation steps 

     Export the corporate Root CA from Windows
    Option A (GUI)
     

     Win+R → certlm.msc → OK (Local Computer certificates)
     Trusted Root Certification Authorities → Certificates
     Locate your corporate interception CA (example: “<ORG_INTERCEPTION_CA>”)
     Right-click → All Tasks → Export → Base‑64 encoded X.509 (.CER) → save to C:\Temp\corp-root.cer
     

Option B (PowerShell, as Administrator) 

     New-Item -ItemType Directory -Force C:\Temp | Out-Null
     $out="C:\Temp\corp-root.cer"
     Get-ChildItem Cert:\LocalMachine\Root |
    Where-Object { $_.Subject -like "<ORG_INTERCEPTION_CA_CN>" } |
    Export-Certificate -FilePath $out -Force
     

     Copy the CA file into WSL
     

     In WSL:
    ls /mnt/c/Temp/corp-root.cer   # should exist
    cp /mnt/c/Temp/corp-root.cer ~/
     

     Install ca-certificates if missing
     

     which update-ca-certificates || sudo apt update && sudo apt install -y ca-certificates
     

     Add the CA to the Linux trust store
     

     sudo mkdir -p /usr/local/share/ca-certificates/extra
     sudo cp ~/corp-root.cer /usr/local/share/ca-certificates/extra/corp-root.crt
     sudo update-ca-certificates
    Expected message includes: “1 added, 0 removed; done.”
    Note: A warning like “rehash: skipping ca-certificates.crt” is harmless.
     

Validation 

A) HTTPS without -k 

     curl -I https://example.com 
    Expected: 200 OK (or 301/302), no certificate error.
     

B) OpenSSL verification 

     openssl s_client -connect example.com:443 -servername example.com -brief </dev/null | grep -i "Verification"
    Expected: Verification: OK
     

C) Package manager 

     sudo apt update
    Expected: completes without TLS/cert errors.
     

Optional: explicit proxy variables (only if your environment requires them) 

     export https_proxy=http://proxy.mycorp.local:3128 
     export http_proxy=http://proxy.mycorp.local:3128 
     export no_proxy=localhost,127.0.0.1,.mycorp.local
    Persist by adding to ~/.bashrc if needed.
     

Alternative if you cannot export from Windows 

     Extract the CA from a live TLS session:
    openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null > chain.pem
     Open chain.pem, locate the top issuer that matches your corporate CA (Subject/CN), copy that cert block (from BEGIN to END) into ~/corp-root.crt
     Then proceed with step 4 (copy to /usr/local/share/ca-certificates/extra and update-ca-certificates)
     

Rollback (remove trust later) 

     sudo rm /usr/local/share/ca-certificates/extra/corp-root.crt
     sudo update-ca-certificates --fresh
     Re-test: curl https://example.com  should fail again with cert warning (expected after removal)
     

Security notes 

     Import this corporate Root CA only on corporate machines or when connected to the corporate network/policy. Whoever controls that CA can intercept/decrypt HTTPS from that machine.
     Do not add unknown CAs. Verify the CA subject matches your organization’s documented interception CA.
     

Troubleshooting 

     update-ca-certificates: command not found
    -> sudo apt update && sudo apt install -y ca-certificates
     curl still fails with “Could not resolve host”
    -> Check /etc/resolv.conf and DNS; example:
       sudo tee /etc/resolv.conf >/dev/null <<EOF
       nameserver 1.1.1.1
       nameserver 8.8.8.8
       EOF
     systemd not running (affects systemctl/journalctl, not CA import)
    -> Ensure /etc/wsl.conf has:
       [boot]
       systemd=true
       Then: wsl --shutdown (in PowerShell), reopen Ubuntu.
     Mixed user/session state (“no distros installed” in one shell, but Ubuntu banner in another)
    -> Ensure you’re using the same Windows user/session; run wsl -l -v in the same PowerShell you launch WSL from.
     

Appendix: Example detection outputs we saw 

     curl -I https://example.com  → curl: (60) SSL certificate problem: self-signed certificate in certificate chain
     openssl s_client (excerpt):
    depth=1 C = DE, O = <ORG_INTERCEPTION_CA>, OU = Security, CN = <ORG_INTERCEPTION_CA_CN>
    Verification error: self-signed certificate in certificate chain
     After fix:
    update-ca-certificates → “1 added, 0 removed; done.”
    curl -I https://example.com  → HTTP/2 200
    openssl s_client … → Verification: OK
     

