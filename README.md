# Milkychronos-MC-
Smart contract untuk koin MC dengan suplai 10 juta
root@202.155.13.221's password:.RVSqI95!Cxk89%import hashlib
nano templates/manifest.json
{
  "short_name": "Dompet MC",
  "name": "Dompet Digital Blockchain MC",
  "icons": [
    {
      "src": "https://flaticon.com",
      "type": "image/png",
      "sizes": "512x512"
    }
  ],
  "start_url": "/",
  "background_color": "#0f172a",
  "theme_color": "#1e293b",
  "display": "standalone",
  "orientation": "portrait"
}<link rel="manifest" href="/manifest.json">
@app.route('/manifest.json')
def manifest():
    return app.send_static_file('manifest.json')
    
