FILE_DB = "mahasiswa.txt"


def tampilkan_menu():
    print("===== MENU PENGELOLAAN MAHASISWA =====")
    print("1. Tambah Mahasiswa")
    print("2. Tampilkan Semua Mahasiswa")
    print("3. Cari Mahasiswa (NIM)")
    print("4. Hapus Mahasiswa")
    print("5. Keluar")


def tambah_mahasiswa():
    nim = input("Masukkan NIM: ")
    nama = input("Masukkan Nama: ")
    prodi = input("Masukkan Program Studi: ")

    with open(FILE_DB, "a") as file:
        file.write(f"{nim}|{nama}|{prodi}\n")

    print("Data mahasiswa berhasil ditambahkan.")


def tampilkan_semua_mahasiswa():
    try:
        with open(FILE_DB, "r") as file:
            data = file.readlines()

        if not data:
            print("Belum ada data mahasiswa.")
            return

        print("\nDaftar Mahasiswa:")
        for baris in data:
            nim, nama, prodi = baris.strip().split("|")
            print(f"NIM: {nim}, Nama: {nama}, Prodi: {prodi}")

    except FileNotFoundError:
        print("Belum ada data mahasiswa.")


def cari_mahasiswa():
    nim_cari = input("Masukkan NIM yang dicari: ")

    try:
        with open(FILE_DB, "r") as file:
            for baris in file:
                nim, nama, prodi = baris.strip().split("|")
                if nim == nim_cari:
                    print(f"Data ditemukan → Nama: {nama}, Prodi: {prodi}")
                    return
        print("Mahasiswa tidak ditemukan.")

    except FileNotFoundError:
        print("Database belum tersedia.")


def hapus_mahasiswa():
    nim_hapus = input("Masukkan NIM yang akan dihapus: ")
    ditemukan = False

    try:
        with open(FILE_DB, "r") as file:
            data = file.readlines()

        with open(FILE_DB, "w") as file:
            for baris in data:
                nim, nama, prodi = baris.strip().split("|")
                if nim != nim_hapus:
                    file.write(baris)
                else:
                    ditemukan = True

        if ditemukan:
            print("Data mahasiswa berhasil dihapus.")
        else:
            print("Mahasiswa tidak ditemukan.")

    except FileNotFoundError:
        print("Database belum tersedia.")


# Program utama
while True:
    tampilkan_menu()
    pilihan = input("Pilih menu (1-5): ")

    if pilihan == "1":
        tambah_mahasiswa()
    elif pilihan == "2":
        tampilkan_semua_mahasiswa()
    elif pilihan == "3":
        cari_mahasiswa()
    elif pilihan == "4":
        hapus_mahasiswa()
    elif pilihan == "5":
        print("Terima kasih, program selesai.")
        break
    else:
        print("Pilihan tidak valid!")

    print()