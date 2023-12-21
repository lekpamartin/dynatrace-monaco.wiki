Monaco est un binaire disponible sur 


* Linux
```bash
curl -L https://github.com/Dynatrace/dynatrace-configuration-as-code/releases/latest/download/monaco-linux-amd64 -o monaco-linux-amd64
mv monaco-linux-amd64 monaco
chmod +x monaco
sudo mv monaco /usr/local/bin/
```

* Windows
```bash
Invoke-WebRequest -URI https://github.com/Dynatrace/dynatrace-configuration-as-code/releases/latest/download/monaco-windows-amd64.exe -OutFile monaco.exe
```

* macOS
```bash
curl -L https://github.com/Dynatrace/dynatrace-configuration-as-code/releases/latest/download/monaco-linux-amd64 -o monaco-linux-amd64
mv monaco-linux-amd64 monaco
chmod +x monaco
sudo mv monaco /usr/local/bin/
```

* Docker
```bash
docker pull ghcr.io/lekpamartin/dynatrace-monaco:main
```
Le Dockerfile utilisé est disponible dans ce repo
