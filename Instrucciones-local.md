Sí, **todo se corre en la terminal de WSL** (Ubuntu/Linux).

### Configuración inicial (se hace 1 sola vez en WSL)
Abrí una terminal de WSL y pegá estas 3 líneas para crear dos comandos cortos (`fotoapp` y `fotoapp-celu`):

```bash
echo "alias fotoapp='python3 ~/proyectos/gc-foto-app/server.py 8080'" >> ~/.bashrc
echo "alias fotoapp-celu='ssh -o ServerAliveInterval=30 -R 80:localhost:8080 serveo.net'" >> ~/.bashrc
source ~/.bashrc
```

```bash
sed -i '/^fotoapp-celu()/,/^}/d' ~/.bashrc
cat << 'EOF' >> ~/.bashrc
fotoapp-celu() {
  ssh -T -o ServerAliveInterval=30 -R 80:localhost:8080 serveo.net 2>&1 | while IFS= read -r line; do
    echo "$line"
    url=$(echo "$line" | grep -oE 'https://[a-zA-Z0-9.-]+\.serveousercontent\.com')
    if [ -n "$url" ]; then
      python3 -c "import qrcode; q=qrcode.QRCode(border=1); q.add_data('$url'); q.print_ascii(invert=True)"
    fi
  done
}
EOF
source ~/.bashrc
```

---

### Uso en PC (local)
1. Abrí una terminal de **WSL**.
2. Escribí:
   ```bash
   fotoapp
   ```
3. Abrí en tu navegador de Windows:
   - App de carga: http://localhost:8080/
   - Vista galería demo: http://localhost:8080/galeria-demo.html
4. Para detenerlo: `Ctrl + C`.

---

### Uso en el celular (paso a paso)
1. En la **Terminal 1 de WSL**, dejá corriendo el servidor:
   ```bash
   fotoapp
   ```
   *(No cierres esta ventana).*
2. Abrí una **Terminal 2 de WSL** y ejecutá:
   ```bash
   fotoapp-celu
   ```
3. En unos segundos va a aparecer una línea así:
   ```text
   Forwarding HTTP traffic from https://xxxx-xxx.serveousercontent.com
   ```
4. Abrí esa dirección `https://...` en el navegador de tu celular (si Serveo te muestra una pantalla de aviso la primera vez, tocá continuar).
5. Cuando termines de probar, presioná `Ctrl + C` en ambas terminales para cerrar el túnel y el servidor.

*(Nota: el túnel gratuito de Serveo vence a los ~10 minutos; si se desconecta, presionás `Ctrl + C` en la Terminal 2 y volvés a escribir `fotoapp-celu` para obtener un enlace nuevo).*