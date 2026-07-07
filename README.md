# Milkychronos-MC-
Smart contract untuk koin MC dengan suplai 10 juta
root@202.155.13.221's password:.RVSqI95!Cxk89%import hashlib,
import hashlib
import time
import json
import re
import os
import shutil
from flask import Flask, jsonify, request, render_template

class Block:
    def __init__(self, index, transactions, previous_hash, timestamp=None, nonce=0, block_hash=None):
        self.index = index
        self.timestamp = timestamp if timestamp else time.time()
        self.transactions = transactions
        self.previous_hash = previous_hash
        self.nonce = nonce
        self.hash = block_hash if block_hash else self.calculate_hash()

    def calculate_hash(self):
        block_string = json.dumps({
            "index": self.index,
            "timestamp": self.timestamp,
            "transactions": self.transactions,
            "previous_hash": self.previous_hash,
            "nonce": self.nonce
        }, sort_keys=True).encode()
        return hashlib.sha256(block_string).hexdigest()

    def mine_block(self, difficulty):
        target = "0" * difficulty
        while self.hash[:difficulty] != target:
            self.nonce += 1
            self.hash = self.calculate_hash()

class Blockchain:
    def __init__(self):
        self.db_filename = "blockchain_db.json"
        # Lokasi mount USB standar di Linux/VPS (Bisa disesuaikan, misal: /media/usb atau /mnt/usb)
        self.usb_mount_path = "/mnt/usb" 
        
        self.chain = []
        self.pending_transactions = []
        self.difficulty = 2
        self.users = {}
        self.vouchers = {}
        
        self.COIN_SYMBOL = "MC"          
        self.MAX_SUPPLY = 30000000       
        self.INITIAL_ALLOCATION = 10000000 
        self.total_circulating_coins = 0 
        self.mining_reward = 50          
        self.admin_email = "nmara5220@gmail.com"

        if os.path.exists(self.db_filename):
            self.load_from_db()
        else:
            self.register_user(self.admin_email, "190619", simpan_ke_db=False)
            self.create_genesis_block()
            self.save_to_db()

    def save_to_db(self):
        serializable_chain = [{"index": b.index, "timestamp": b.timestamp, "transactions": b.transactions, "previous_hash": b.previous_hash, "nonce": b.nonce, "hash": b.hash} for b in self.chain]
        data_to_save = {
            "chain": serializable_chain, 
            "users": self.users, 
            "vouchers": self.vouchers,
            "total_circulating_coins": self.total_circulating_coins
        }
        with open(self.db_filename, "w") as f:
            json.dump(data_to_save, f, indent=4)
            
        # Otomatis backup seluruh database ke USB jika USB terpasang di VPS
        if os.path.exists(self.usb_mount_path):
            try:
                shutil.copy(self.db_filename, os.path.join(self.usb_mount_path, "blockchain_master_backup.json"))
            except Exception:
                pass

    def load_from_db(self):
        with open(self.db_filename, "r") as f:
            data = json.load(f)
        self.users = data.get("users", {})
        self.vouchers = data.get("vouchers", {})
        self.total_circulating_coins = data.get("total_circulating_coins", 0)
        self.chain = [Block(b["index"], b["transactions"], b["previous_hash"], b["timestamp"], b["nonce"], b["hash"]) for b in data["chain"]]

    def is_valid_email(self, email):
        return re.match(r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$", email) is not None

    def register_user(self, email, password, simpan_ke_db=True):
        if not self.is_valid_email(email) or email in self.users:
            return False
        self.users[email] = {"password_hash": hashlib.sha256(password.encode()).hexdigest(), "balance": 0}
        if simpan_ke_db: self.save_to_db()
        return True

    def verify_user(self, email, password):
        if email not in self.users: return False
        return self.users[email]["password_hash"] == hashlib.sha256(password.encode()).hexdigest()

    def create_genesis_block(self):
        genesis_transaction = {"sender": "Sistem Pusat", "receiver": self.admin_email, "amount": self.INITIAL_ALLOCATION, "symbol": self.COIN_SYMBOL, "note": "Genesis"}
        self.total_circulating_coins += self.INITIAL_ALLOCATION
        self.users[self.admin_email]["balance"] += self.INITIAL_ALLOCATION
        self.chain.append(Block(0, [genesis_transaction], "0"))

    def add_transaction(self, sender, receiver, amount, password=None):
        if sender != "Sistem Pusat" and not sender.startswith("VCHR-PUB-"):
            if not self.verify_user(sender, password) or self.users[sender]["balance"] < amount: return False
        if not receiver.startswith("VCHR-PUB-") and receiver not in self.users: return False

        if sender != "Sistem Pusat" and not sender.startswith("VCHR-PUB-"): 
            self.users[sender]["balance"] -= amount
        if not receiver.startswith("VCHR-PUB-"): 
            self.users[receiver]["balance"] += amount

        self.pending_transactions.append({"sender": sender, "receiver": receiver, "amount": amount, "symbol": self.COIN_SYMBOL, "timestamp": time.time()})
        return True

    def mine_pending_transactions(self, miner_email, password):
        if not self.verify_user(miner_email, password): return False
        if self.total_circulating_coins + self.mining_reward <= self.MAX_SUPPLY:
            self.add_transaction("Sistem Pusat", miner_email, self.mining_reward)
            self.total_circulating_coins += self.mining_reward

        new_block = Block(len(self.chain), self.pending_transactions, self.chain[-1].hash)
        new_block.mine_block(self.difficulty)
        self.chain.append(new_block)
        self.pending_transactions = []
        self.save_to_db()
        return True

    # === FITUR VOUCHER OFFLINE ===
    def buat_voucher(self, email_pembuat, jumlah, password):
        if not self.verify_user(email_pembuat, password) or self.users[email_pembuat]["balance"] < jumlah:
            return None
        
        id_voucher = str(uuid.uuid4())[:8].upper()
        kunci_publik = f"VCHR-PUB-{id_voucher}"
        kunci_privat = f"VCHR-PRV-{id_voucher}"
        
        self.vouchers[kunci_publik] = {
            "secret_hash": hashlib.sha256(kunci_privat.encode()).hexdigest(),
            "amount": jumlah,
            "status": "AKTIF"
        }
        
        self.add_transaction(email_pembuat, kunci_publik, jumlah, password)
        self.save_to_db()
        return kunci_privat

    def klaim_voucher(self, kode_rahasia, email_penerima):
        hash_input = hashlib.sha256(kode_rahasia.encode()).hexdigest()
        for pub_key, data in self.vouchers.items():
            if data["secret_hash"] == hash_input and data["status"] == "AKTIF":
                jumlah = data["amount"]
                if self.add_transaction(pub_key, email_penerima, jumlah):
                    data["status"] = "TERPAKAI"
                    self.save_to_db()
                    return jumlah
        return 0

    # === FITUR SIMPAN SALDO MANDIRI KE USB ===
    def simpan_dompet_ke_usb(self, email, password):
        if not self.verify_user(email, password):
            return False, "Otorisasi akun salah!"
            
        if not os.path.exists(self.usb_mount_path):
            return False, f"Gagal ekspor: Drive USB tidak terdeteksi di direktori {self.usb_mount_path} server VPS!"
            
        data_dompet = {
            "owner": email,
            "balance": self.users[email]["balance"],
            "coin_symbol": self.COIN_SYMBOL,
            "exported_at": time.time(),
            "secure_signature": hashlib.sha256(f"{email}{self.users[email]['balance']}".encode()).hexdigest()
        }
        
        filename = f"wallet_key_{email.replace('@', '_')}.json"
        usb_file_path = os.path.join(self.usb_mount_path, filename)
        
        with open(usb_file_path, "w") as f:
            json.dump(data_dompet, f, indent=4)
        return True, f"Kunci saldo aman ter-eksport fisik ke USB: {usb_file_path}"

app = Flask(__name__)
blockchain = Blockchain()

@app.route('/')
def home(): return render_template('index.html')

@app.route('/register', methods=['POST'])
def register():
    v = request.get_json()
    if blockchain.register_user(v.get('email'), v.get('password')): 
        return jsonify({"message": "Registrasi akun sukses!"}), 201
    return jsonify({"message": "Registrasi gagal, email tidak valid atau sudah ada"}), 400

@app.route('/login', methods=['POST'])
def login():
    v = request.get_json()
    if blockchain.verify_user(v.get('email'), v.get('password')):
        return jsonify({"message": "Login berhasil!", "email": v.get('email')}), 200
    return jsonify({"message": "Email atau password Anda salah"}), 401

@app.route('/transaction', methods=['POST'])
def transaction():
    v = request.get_json()
    if blockchain.add_transaction(v.get('sender'), v.get('receiver'), float(v.get('amount')), v.get('password')):
        return jsonify({"message": "Koin MC sukses dikirim!"}), 200
    return jsonify({"message": "Transaksi ditolak (Sandi salah/Saldo kurang)"}), 400

@app.route('/mine', methods=['POST'])
def mine():
    v = request.get_json()
    if blockchain.mine_pending_transactions(v.get('email'), v.get('password')):
        return jsonify({"message": f"Sukses pecahkan blok! +{blockchain.mining_reward} MC ditambahkan."}), 200
    return jsonify({"message": "Gagal menambang, otorisasi ditolak"}), 400

@app.route('/balance/<email>', methods=['GET'])
def get_balance(email):
    if email in blockchain.users: 
        return jsonify({"email": email, "balance": blockchain.users[email]["balance"], "symbol": blockchain.COIN_SYMBOL}), 200
    return jsonify({"message": "User tidak terdaftar"}), 404

@app.route('/chain', methods=['GET'])
def get_chain():
    return jsonify({"length": len(blockchain.chain), "total_supply": blockchain.total_circulating_coins, "symbol": blockchain.COIN_SYMBOL}), 200

# Endpoint QRIS Simulasi Pembuatan & Pembayaran
@app.route('/qris/generate', methods=['POST'])
<uses-permission android:name="android.permission.INTERNET" />
WebView webView = findViewById(R.id.webview_wallet);
webView.getSettings().setJavaScriptEnabled(true); // Wajib agar tombol HTML berfungsi
webView.setWebViewClient(new WebViewClient());
webView.loadUrl("http://IP_VPS_ANDA:5000"); // Ganti dengan IP VPS asli Anda
pkg update && pkg install nodejs openjdk-17 -y
npm install -y -g cordova
cd ..
cordova build android --release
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
}
<link rel="manifest" href="/manifest.json">
