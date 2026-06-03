# Parent Class
class AlatPembayaran:
    def proses_bayar(self, jumlah):
        print(f"Memproses pembayaran sebesar Rp{jumlah}")

# Child Class 1
class KartuKredit(AlatPembayaran):
    def proses_bayar(self, jumlah):
        print(f"Pembayaran Rp{jumlah} berhasil menggunakan Kartu Kredit.")

# Child Class 2
class EWallet(AlatPembayaran):
    def proses_bayar(self, jumlah):
        print(f"Pembayaran Rp{jumlah} berhasil menggunakan E-Wallet.")

# Program Utama
bayar1 = KartuKredit()
bayar2 = EWallet()

bayar1.proses_bayar(500000)
bayar2.proses_bayar(150000)