# Integració API Loxone Miniserver

## Endpoint per rebre lectures de consum

Afegeix un endpoint al teu VPS fora de l'aplicació Streamlit.
Recomanem crear un script Python separat amb FastAPI o Flask.

### Exemple amb Flask (arxiu: api_loxone.py)

```python
from flask import Flask, request
import sqlite3

app = Flask(__name__)
DB = "lloses.db"
TOKEN = "el_teu_token_secret"  # Canvia-ho!

@app.route("/api/lectura")
def lectura():
    token = request.args.get("token","")
    if token != TOKEN:
        return "Unauthorized", 401
    vecino_id = int(request.args.get("vecino_id",0))
    anyo      = int(request.args.get("anyo",2026))
    mes       = int(request.args.get("mes",1))
    m3        = float(request.args.get("m3",0))
    con = sqlite3.connect(DB)
    ex = con.execute("SELECT id FROM consumos WHERE vecino_id=? AND anyo=? AND mes=?",
                     (vecino_id,anyo,mes)).fetchone()
    if ex:
        con.execute("UPDATE consumos SET m3=?,fuente=? WHERE id=?",(m3,"loxone",ex[0]))
    else:
        con.execute("INSERT INTO consumos (vecino_id,anyo,mes,m3,fuente) VALUES (?,?,?,?,?)",
                    (vecino_id,anyo,mes,m3,"loxone"))
    con.commit(); con.close()
    return "OK", 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### Configuració a Loxone Config
1. Obre Loxone Config
2. Afegeix un "Virtual HTTP Output"
3. URL del comando:
   http://TU_IP:5000/api/lectura?vecino_id=<ID>&anyo=<ANY>&mes=<MES>&m3=<VALOR>&token=TOKEN
4. Programa l'enviament a finals de mes

### IDs dels veins
- Joan Puig → vecino_id=1
- Maria Sala → vecino_id=2
- Pere Font  → vecino_id=3
- Anna Roca  → vecino_id=4
...etc (consulteu la taula vecinos de la BD)

### Llançar l'API al VPS
```bash
pip install flask
nohup python api_loxone.py &
```
