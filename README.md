# Tutorial Module 11: Deployment on Kubernetes

**Nama:** Christna Yosua Rotinsulu  
**NPM:** 2406495691  

---

## Refleksi Tutorial

### 1. Refleksi: Hello Minikube
**Bandingkan log aplikasi sebelum dan sesudah saya mengeksposnya sebagai Service.**
*   **Sebelum diekspos:** Log aplikasi hanya menunjukkan proses internal startup server. Saya tidak melihat adanya log aktivitas dari luar karena aplikasi belum bisa menerima trafik dari internet atau host.
*   **Sesudah diekspos:** Setelah saya menjalankan perintah `kubectl expose`, saya dapat mengakses aplikasi melalui browser. Setiap kali saya menyegarkan (refresh) halaman aplikasi di browser, saya melihat jumlah log di terminal meningkat. Hal ini menunjukkan bahwa Service berhasil meneruskan trafik dari luar ke dalam pod aplikasi saya.

**Apa tujuan dari opsi `-n` pada perintah `kubectl get`?**
*   Opsi `-n` (singkatan dari namespace) digunakan untuk melihat sumber daya (resource) pada lingkungan isolasi tertentu. Secara default, Kubernetes menggunakan namespace `default`. Namun, komponen sistem seperti `metrics-server` berada di namespace `kube-system`. Saya menggunakan `-n kube-system` agar saya bisa memantau pod yang tidak muncul di daftar default saya.

---

### 2. Refleksi: Rolling Update & Kubernetes Manifest File
**Apa perbedaan antara strategi deployment Rolling Update dan Recreate?**
*   **Rolling Update:** Strategi ini mengganti pod lama dengan pod baru secara bertahap (satu per satu atau sesuai persentase tertentu). Keunggulannya adalah aplikasi tetap bisa diakses tanpa ada waktu henti (*zero downtime*). Saya telah mempraktikkannya saat memperbarui aplikasi Spring Petclinic dari versi 3.0.2 ke 3.2.1.
*   **Recreate:** Strategi ini akan mematikan semua pod lama sekaligus sebelum menyalakan pod baru. Kelemahannya adalah akan terjadi jeda waktu di mana aplikasi tidak bisa diakses sama sekali (*downtime*) sampai pod baru siap.

**What are the benefits of using Kubernetes manifest files?**
*   **Konsistensi (IaC):** Saya bisa menyimpan konfigurasi infrastruktur sebagai kode. Ini memastikan bahwa jika saya mendeploy ulang di masa depan, hasilnya akan tetap sama.
*   **Efisiensi:** Saya cukup menjalankan satu perintah `kubectl apply -f <nama_file>` daripada harus mengetik banyak perintah baris satu per satu di terminal.
*   **Dokumentasi & Versi:** File ini bisa saya simpan di Git (seperti yang saya lakukan sekarang), sehingga saya bisa melacak perubahan konfigurasi dari waktu ke waktu.

---

## Bagian Bonus: Strategi Recreate

Saya juga mencoba menerapkan strategi **Recreate** menggunakan file manifest tambahan `recreate-manifest.yaml`. 

**Percobaan saya:**
1. Saya membuat file manifest dengan `strategy: type: Recreate`.
2. Saya menjalankan `kubectl apply -f recreate-manifest.yaml`.
3. Saya memperbarui image ke versi terbaru dan memantau pod dengan `kubectl get pods`.

**Hasil Pengamatan:**
Berbeda dengan Rolling Update, saat saya melakukan update pada strategi Recreate, saya melihat semua pod lama langsung berubah status menjadi `Terminating` secara bersamaan. Hanya setelah semua pod lama benar-benar mati, Kubernetes mulai membuat pod baru. Hal ini membuktikan bahwa strategi ini menyebabkan aplikasi saya tidak bisa diakses sama sekali selama masa transisi tersebut.

---

## Konfigurasi Manifest (`k8s-manifests.yaml`)


Berikut adalah cuplikan kode manifest yang saya gunakan untuk mendeploy aplikasi Spring Petclinic:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spring-petclinic-rest
spec:
  replicas: 4 # Saya menggunakan 4 replika untuk ketersediaan tinggi
  selector:
    matchLabels:
      app: spring-petclinic-rest
  template:
    metadata:
      labels:
        app: spring-petclinic-rest
    spec:
      containers:
      - image: docker.io/springcommunity/spring-petclinic-rest:3.2.1
        name: spring-petclinic-rest
        ports:
        - containerPort: 9966
---
apiVersion: v1
kind: Service
metadata:
  name: spring-petclinic-rest
spec:
  ports:
  - port: 9966
    targetPort: 9966
  selector:
    app: spring-petclinic-rest
  type: LoadBalancer
```

---

## Catatan Teknis: Penggunaan Ubuntu WSL2
Saya menjalankan seluruh tutorial ini di dalam lingkungan **Ubuntu WSL2** (Windows Subsystem for Linux). Keputusan ini saya ambil karena perangkat saya menggunakan arsitektur **ARM64**. 

Saat saya mencoba menjalankannya langsung melalui PowerShell Windows, terjadi error runtime Go (`lfstack.push invalid packing`) pada komponen Minikube. Dengan berpindah ke Ubuntu WSL2, Kubernetes dapat berjalan secara lebih stabil dan native di atas kernel Linux, sehingga kendala arsitektur tersebut dapat teratasi dengan baik.
