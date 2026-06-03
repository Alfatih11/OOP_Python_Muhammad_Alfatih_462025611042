# Parent Class
class AlatPembayaran:
    def proses_bayar(self, jumlah):
        print(f"Memproses pembayaran sebesar Rp{jumlah}")


# Child Class 1
class KartuKredit(AlatPembayaran):
    def proses_bayar(self, jumlah):
        print(f"Pembayaran Rp{jumlah} diproses menggunakan Kartu Kredit.")


# Child Class 2
class EWallet(AlatPembayaran):
    def proses_bayar(self, jumlah):
        print(f"Pembayaran Rp{jumlah} diproses menggunakan E-Wallet.")


# Fungsi untuk Duck Typing
def jalankan_transaksi(objek, jumlah):
    objek.proses_bayar(jumlah)


# Membuat objek dari kelas berbeda
kartu = KartuKredit()
ewallet = EWallet()

# Memanggil fungsi yang sama untuk objek berbeda
jalankan_transaksi(kartu, 500000)
jalankan_transaksi(ewallet, 250000)

class QRIS:
    def proses_bayar(self, jumlah):
        print(f"Pembayaran Rp{jumlah} diproses menggunakan QRIS.")

qris = QRIS()
jalankan_transaksi(qris, 100000)
