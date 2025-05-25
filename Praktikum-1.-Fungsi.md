# Global variable for main data array
data_akta = []

class AktaKelahiran:
    def __init__(self, nama, tempat_lahir, tanggal_lahir, alamat, nama_ayah, nama_ibu, no_kk, nik_ayah, nik_ibu):
        self.nama = nama
        self.tempat_lahir = tempat_lahir
        self.tanggal_lahir = tanggal_lahir
        self.alamat = alamat
        self.nama_ayah = nama_ayah
        self.nama_ibu = nama_ibu
        self.no_kk = no_kk
        self.nik_ayah = nik_ayah
        self.nik_ibu = nik_ibu

class User:
    def __init__(self):
        self.username = None
        self.password = None

def login_signup_page():
    user = User()
    print("\n" + "="*33)
    print("    ADMINISTRASI KEPENDUDUKAN    ")
    print("        AKTA KELAHIRAN          ")
    print("="*33)
    print("1. Login")
    print("2. Sign Up")
    print("3. Keluar")
    print("="*33)
    
    choice = input("Pilih menu: ")
    
    if choice == "1":
        user.username = input("Username: ")
        user.password = input("Password: ")
        return user, True
    elif choice == "2":
        user.username = input("Buat username baru: ")
        user.password = input("Buat password baru: ")
        print("\nAkun berhasil dibuat! Silakan login.")
        input("Tekan Enter untuk melanjutkan...")
        return None, False
    elif choice == "3":
        exit()
    else:
        print("\nPilihan tidak valid!")
        input("Tekan Enter untuk melanjutkan...")
        return None, False

def main_menu():
    print("\n" + "="*33)
    print("        MENU UTAMA               ")
    print("="*33)
    print("1. Input Data Akta Kelahiran")
    print("2. Data Akta Kelahiran")
    print("3. Cari Menu")
    print("4. Keluar")
    print("="*33)
    
    choice = input("Pilih menu: ")
    return choice

def sequential_search_menu(menu_list, keyword):
    for i, menu in enumerate(menu_list):
        if keyword.lower() in menu.lower():
            return i
    return -1

def input_data_akta():
    print("\n" + "="*33)
    print("   INPUT DATA AKTA KELAHIRAN     ")
    print("="*33)
    
    nama = input("Nama Lengkap: ")
    tempat_lahir = input("Tempat Lahir: ")
    tanggal_lahir = input("Tanggal Lahir (DD-MM-YYYY): ")
    alamat = input("Alamat: ")
    nama_ayah = input("Nama Ayah: ")
    nama_ibu = input("Nama Ibu: ")
    no_kk = input("No KK: ")
    nik_ayah = input("NIK Ayah: ")
    nik_ibu = input("NIK Ibu: ")
    
    print("\n1. Simpan")
    print("2. Kembali")
    choice = input("Pilih menu: ")
    
    if choice == "1":
        new_akta = AktaKelahiran(nama, tempat_lahir, tanggal_lahir, alamat, 
                                nama_ayah, nama_ibu, no_kk, nik_ayah, nik_ibu)
        data_akta.append(new_akta)
        print("\nData berhasil disimpan!")
        input("Tekan Enter untuk melanjutkan...")
    elif choice == "2":
        return
    else:
        print("\nPilihan tidak valid!")
        input("Tekan Enter untuk melanjutkan...")

def display_data(akta_list):
    print("\n" + "="*130)
    print(" " * 50 + "DATA AKTA KELAHIRAN" + " " * 50)
    print("="*130)
    print("No. | Nama Lengkap       | Tempat Lahir  | Tanggal Lahir | Alamat               | Nama Ayah       | Nama Ibu       | No KK      ")
    print("-"*130)
    
    for i, akta in enumerate(akta_list, 1):
        print(f"{i:3} | {akta.nama[:18]:18} | {akta.tempat_lahir[:13]:13} | {akta.tanggal_lahir:13} | {akta.alamat[:20]:20} | {akta.nama_ayah[:15]:15} | {akta.nama_ibu[:15]:15} | {akta.no_kk[:10]:10}")
    
    print("="*130)

def binary_search_by_name(akta_list, nama):
    low = 0
    high = len(akta_list) - 1
    
    while low <= high:
        mid = (low + high) // 2
        if akta_list[mid].nama.lower() == nama.lower():
            return mid
        elif akta_list[mid].nama.lower() < nama.lower():
            low = mid + 1
        else:
            high = mid - 1
    return -1

def selection_sort_by_name(akta_list, ascending=True):
    n = len(akta_list)
    for i in range(n):
        min_max_idx = i
        for j in range(i+1, n):
            if ascending:
                if akta_list[j].nama.lower() < akta_list[min_max_idx].nama.lower():
                    min_max_idx = j
            else:
                if akta_list[j].nama.lower() > akta_list[min_max_idx].nama.lower():
                    min_max_idx = j
        akta_list[i], akta_list[min_max_idx] = akta_list[min_max_idx], akta_list[i]
    return akta_list

def insertion_sort_by_no_kk(akta_list, ascending=True):
    for i in range(1, len(akta_list)):
        key = akta_list[i]
        j = i - 1
        if ascending:
            while j >= 0 and key.no_kk < akta_list[j].no_kk:
                akta_list[j + 1] = akta_list[j]
                j -= 1
        else:
            while j >= 0 and key.no_kk > akta_list[j].no_kk:
                akta_list[j + 1] = akta_list[j]
                j -= 1
        akta_list[j + 1] = key
    return akta_list

def edit_akta_data(index):
    akta = data_akta[index]
    print("\n" + "="*33)
    print("     EDIT DATA AKTA KELAHIRAN    ")
    print("="*33)
    
    print(f"1. Nama Lengkap: {akta.nama}")
    print(f"2. Tempat Lahir: {akta.tempat_lahir}")
    print(f"3. Tanggal Lahir: {akta.tanggal_lahir}")
    print(f"4. Alamat: {akta.alamat}")
    print(f"5. Nama Ayah: {akta.nama_ayah}")
    print(f"6. Nama Ibu: {akta.nama_ibu}")
    print(f"7. No KK: {akta.no_kk}")
    print(f"8. NIK Ayah: {akta.nik_ayah}")
    print(f"9. NIK Ibu: {akta.nik_ibu}")
    print("10. Simpan Perubahan")
    print("11. Batal Edit")
    print("="*33)
    
    choice = input("Pilih field yang akan diubah: ")
    
    if choice == "1":
        akta.nama = input("Nama Lengkap Baru: ")
    elif choice == "2":
        akta.tempat_lahir = input("Tempat Lahir Baru: ")
    elif choice == "3":
        akta.tanggal_lahir = input("Tanggal Lahir Baru (DD-MM-YYYY): ")
    elif choice == "4":
        akta.alamat = input("Alamat Baru: ")
    elif choice == "5":
        akta.nama_ayah = input("Nama Ayah Baru: ")
    elif choice == "6":
        akta.nama_ibu = input("Nama Ibu Baru: ")
    elif choice == "7":
        akta.no_kk = input("No KK Baru: ")
    elif choice == "8":
        akta.nik_ayah = input("NIK Ayah Baru: ")
    elif choice == "9":
        akta.nik_ibu = input("NIK Ibu Baru: ")
    elif choice == "10":
        print("\nPerubahan berhasil disimpan!")
        input("Tekan Enter untuk melanjutkan...")
        return True
    elif choice == "11":
        return True
    else:
        print("\nPilihan tidak valid!")
        input("Tekan Enter untuk melanjutkan...")
    
    return False

def data_akta_menu():
    while True:
        if not data_akta:
            print("\n" + "="*33)
            print("     DATA AKTA KELAHIRAN         ")
            print("="*33)
            print("Belum ada data akta kelahiran.")
            print("1. Kembali ke Menu Utama")
            print("2. Input Data Baru")
            print("="*33)
            
            choice = input("Pilih menu: ")
            
            if choice == "1":
                return
            elif choice == "2":
                input_data_akta()
            else:
                print("\nPilihan tidak valid!")
                input("Tekan Enter untuk melanjutkan...")
            continue
        
        display_data(data_akta)
        print("\n1. Cari Berdasarkan Nama (Binary Search)")
        print("2. Urutkan Berdasarkan Nama (Selection Sort)")
        print("3. Urutkan Berdasarkan No KK (Insertion Sort)")
        print("4. Edit Data")
        print("5. Hapus Data")
        print("6. Kembali ke Menu Utama")
        print("="*33)
        
        choice = input("Pilih menu: ")
        
        if choice == "1":
            nama_cari = input("\nMasukkan nama yang dicari: ")
            sorted_list = selection_sort_by_name(data_akta.copy(), True)
            index = binary_search_by_name(sorted_list, nama_cari)
            if index != -1:
                print(f"\nData ditemukan:")
                print(f"Nama: {sorted_list[index].nama}")
                print(f"Tempat/Tgl Lahir: {sorted_list[index].tempat_lahir}, {sorted_list[index].tanggal_lahir}")
                print(f"Alamat: {sorted_list[index].alamat}")
                print(f"Orang Tua: {sorted_list[index].nama_ayah} (Ayah) & {sorted_list[index].nama_ibu} (Ibu)")
                print(f"No KK: {sorted_list[index].no_kk}")
            else:
                print("\nData tidak ditemukan!")
            input("\nTekan Enter untuk melanjutkan...")
        
        elif choice == "2":
            print("\n1. Ascending (A-Z)")
            print("2. Descending (Z-A)")
            sort_choice = input("Pilih pengurutan: ")
            if sort_choice == "1":
                sorted_data = selection_sort_by_name(data_akta.copy(), True)
                display_data(sorted_data)
            elif sort_choice == "2":
                sorted_data = selection_sort_by_name(data_akta.copy(), False)
                display_data(sorted_data)
            else:
                print("\nPilihan tidak valid!")
            input("\nTekan Enter untuk melanjutkan...")
        
        elif choice == "3":
            print("\n1. Ascending (0-9)")
            print("2. Descending (9-0)")
            sort_choice = input("Pilih pengurutan: ")
            if sort_choice == "1":
                sorted_data = insertion_sort_by_no_kk(data_akta.copy(), True)
                display_data(sorted_data)
            elif sort_choice == "2":
                sorted_data = insertion_sort_by_no_kk(data_akta.copy(), False)
                display_data(sorted_data)
            else:
                print("\nPilihan tidak valid!")
            input("\nTekan Enter untuk melanjutkan...")
        
        elif choice == "4":
            try:
                no_akta = int(input("\nMasukkan nomor data yang akan diubah: ")) - 1
                if 0 <= no_akta < len(data_akta):
                    while not edit_akta_data(no_akta):
                        pass
                else:
                    print("\nNomor data tidak valid!")
                    input("Tekan Enter untuk melanjutkan...")
            except ValueError:
                print("\nInput harus berupa angka!")
                input("Tekan Enter untuk melanjutkan...")
        
        elif choice == "5":
            try:
                no_akta = int(input("\nMasukkan nomor data yang akan dihapus: ")) - 1
                if 0 <= no_akta < len(data_akta):
                    confirm = input(f"\nApakah Anda yakin ingin menghapus data {data_akta[no_akta].nama}? (y/n): ")
                    if confirm.lower() == 'y':
                        del data_akta[no_akta]
                        print("\nData berhasil dihapus!")
                    else:
                        print("\nPenghapusan dibatalkan!")
                    input("Tekan Enter untuk melanjutkan...")
                else:
                    print("\nNomor data tidak valid!")
                    input("Tekan Enter untuk melanjutkan...")
            except ValueError:
                print("\nInput harus berupa angka!")
                input("Tekan Enter untuk melanjutkan...")
        
        elif choice == "6":
            return
        
        else:
            print("\nPilihan tidak valid!")
            input("Tekan Enter untuk melanjutkan...")

def search_menu():
    print("\n" + "="*33)
    print("          CARI MENU              ")
    print("="*33)
    print("Menu yang tersedia:")
    menu_list = [
        "Input Data Akta Kelahiran",
        "Data Akta Kelahiran",
        "Keluar"
    ]
    
    for i, menu in enumerate(menu_list, 1):
        print(f"{i}. {menu}")
    
    keyword = input("\nMasukkan kata kunci pencarian menu: ")
    found_index = sequential_search_menu(menu_list, keyword)
    
    if found_index != -1:
        print(f"\nMenu '{menu_list[found_index]}' ditemukan!")
    else:
        print("\nMenu tidak ditemukan!")
    
    input("\nTekan Enter untuk melanjutkan...")

def main():
    logged_in = False
    user = None
    
    while True:
        if not logged_in:
            user, logged_in = login_signup_page()
            if not logged_in:
                continue
        
        choice = main_menu()
        
        if choice == "1":
            input_data_akta()
        elif choice == "2":
            data_akta_menu()
        elif choice == "3":
            search_menu()
        elif choice == "4":
            logged_in = False
            user = None
        else:
            print("\nPilihan tidak valid!")
            input("Tekan Enter untuk melanjutkan...")

if __name__ == "__main__":
    main()