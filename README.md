import java.util.ArrayList;
import java.util.Scanner;
class Barang {
    String namaBarang;
    int stok;

    // Constructor
    Barang(String namaBarang, int stok) {
        this.namaBarang = namaBarang;
        this.stok = stok;
    }

    // Method tambah stok
    void stokMasuk(int jumlah) {
        stok += jumlah;
        System.out.println("Stok berhasil ditambahkan!");
    }

    // Tampilkan data barang
    void tampilkanBarang() {
        System.out.println("Nama Barang : " + namaBarang);
        System.out.println("Jumlah Stok : " + stok);
        System.out.println("--------------------------");
    }
}

public class SmartInventory {
    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        ArrayList<Barang> daftarBarang = new ArrayList<>();

        // Data awal
        daftarBarang.add(new Barang("Laptop", 10));
        daftarBarang.add(new Barang("Mouse", 20));

        int pilihan;

        do {
            System.out.println("=== SMART INVENTORY ===");
            System.out.println("1. Lihat Barang");
            System.out.println("2. Stok Masuk");
            System.out.println("3. Keluar");
            System.out.print("Pilih menu: ");
            pilihan = input.nextInt();
            input.nextLine();

            switch (pilihan) {

                case 1:
                    System.out.println("\nDaftar Barang");
                    for (Barang barang : daftarBarang) {
                        barang.tampilkanBarang();
                    }
                    break;

                case 2:
                    System.out.print("Masukkan nama barang: ");
                    String nama = input.nextLine();

                    boolean ditemukan = false;

                    for (Barang barang : daftarBarang) {

                        if (barang.namaBarang.equalsIgnoreCase(nama)) {

                            System.out.print("Jumlah stok masuk: ");
                            int jumlah = input.nextInt();

                            barang.stokMasuk(jumlah);

                            ditemukan = true;
                        }
                    }

                    if (!ditemukan) {
                        System.out.println("Barang tidak ditemukan!");
                    }

                    break;

                case 3:
                    System.out.println("Program selesai.");
                    break;

                default:
                    System.out.println("Pilihan tidak tersedia!");
            }

        } while (pilihan != 3);

        input.close();
    }
}
