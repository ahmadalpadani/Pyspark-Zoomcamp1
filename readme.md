# Spark Batch

## 1. Install Spark (With Linux)

### Step 1: Cek apakah sudah ada ubuntu atau tidak di local

```bash 
wsl --list --verbose
```

### Step 2: Jika sudah ubuntu, maka jalankan

```bash
wsl -d Ubuntu
```

### step 3: Setelah masuk ke Ubuntu, jalankan ini satu persatu

```bash 
sudo apt update
sudo apt install openjdk-17-jdk python3-pip python3-venv -y
```

### Step 4: Buat virtual environtment agar tidak berantaka

```bash 
python3 -m venv ~/pyspark-zoomcamp-venv
source ~/pyspark-zoomcamp-venv/bin/activate
```
pasang paketnya 

```bash
pip install pyspark jupyter pandas pyarrow
```

### Step 5: Buat Jupyter Notebook

Buat directory notebook 

```bash 
mkdir notebook
cd notebbok 
```

Jalankan jupyter notebook di folder notebook

```bash 
jupyter notebook
```