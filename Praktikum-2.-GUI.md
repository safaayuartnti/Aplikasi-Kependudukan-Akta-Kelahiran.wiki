%pip install ttkbootstrap
import tkinter as tk
from tkinter import messagebox, ttk
import ttkbootstrap as ttk
from ttkbootstrap.constants import *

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

class App:
    def __init__(self, root):
        self.root = root
        self.root.title("Administrasi Kependudukan - Akta Kelahiran")
        self.root.geometry("1000x600")
        self.style = ttk.Style(theme="minty")
        
        # Application data
        self.data_akta = []
        self.users = {}  # Dictionary to store username:password pairs
        self.current_user = None
        
        # Create all frames
        self.create_login_frame()
        self.create_signup_frame()
        self.create_main_menu_frame()
        self.create_input_data_frame()
        self.create_data_akta_frame()
        
        # Start with login frame
        self.show_login()
    
    def create_login_frame(self):
        self.login_frame = ttk.Frame(self.root)
        
        ttk.Label(self.login_frame, text="LOGIN", font=('Helvetica', 16, 'bold')).grid(row=0, column=0, columnspan=2, pady=10)
        
        ttk.Label(self.login_frame, text="Username:").grid(row=1, column=0, padx=5, pady=5, sticky='e')
        self.login_username_entry = ttk.Entry(self.login_frame)
        self.login_username_entry.grid(row=1, column=1, padx=5, pady=5)
        
        ttk.Label(self.login_frame, text="Password:").grid(row=2, column=0, padx=5, pady=5, sticky='e')
        self.login_password_entry = ttk.Entry(self.login_frame, show="*")
        self.login_password_entry.grid(row=2, column=1, padx=5, pady=5)
        
        ttk.Button(self.login_frame, text="Login", command=self.login, bootstyle=SUCCESS).grid(row=3, column=0, columnspan=2, pady=10, sticky='we')
        ttk.Button(self.login_frame, text="Sign Up", command=self.show_signup, bootstyle=INFO).grid(row=4, column=0, columnspan=2, pady=5, sticky='we')
    
    def create_signup_frame(self):
        self.signup_frame = ttk.Frame(self.root)
        
        ttk.Label(self.signup_frame, text="SIGN UP", font=('Helvetica', 16, 'bold')).grid(row=0, column=0, columnspan=2, pady=10)
        
        ttk.Label(self.signup_frame, text="Username:").grid(row=1, column=0, padx=5, pady=5, sticky='e')
        self.signup_username_entry = ttk.Entry(self.signup_frame)
        self.signup_username_entry.grid(row=1, column=1, padx=5, pady=5)
        
        ttk.Label(self.signup_frame, text="Password:").grid(row=2, column=0, padx=5, pady=5, sticky='e')
        self.signup_password_entry = ttk.Entry(self.signup_frame, show="*")
        self.signup_password_entry.grid(row=2, column=1, padx=5, pady=5)
        
        ttk.Label(self.signup_frame, text="Konfirmasi Password:").grid(row=3, column=0, padx=5, pady=5, sticky='e')
        self.signup_confirm_password_entry = ttk.Entry(self.signup_frame, show="*")
        self.signup_confirm_password_entry.grid(row=3, column=1, padx=5, pady=5)
        
        ttk.Button(self.signup_frame, text="Sign up", command=self.signup, bootstyle=SUCCESS).grid(row=4, column=0, columnspan=2, pady=10, sticky='we')
        ttk.Button(self.signup_frame, text="Kembali", command=self.show_login, bootstyle=SECONDARY).grid(row=5, column=0, columnspan=2, pady=5, sticky='we')
    
    def create_main_menu_frame(self):
        self.main_menu_frame = ttk.Frame(self.root)

        # Menu buttons
        ttk.Label(self.main_menu_frame, text="MENU UTAMA", font=('Helvetica', 16, 'bold')).pack(pady=20)

        # Search menu bar at the top
        search_frame = ttk.Frame(self.main_menu_frame)
        search_frame.pack(pady=10, fill=tk.X)
        
        ttk.Label(search_frame, text="Cari Menu:").pack(side=tk.LEFT, padx=5)
        self.menu_search_entry = ttk.Entry(search_frame)
        self.menu_search_entry.pack(side=tk.LEFT, padx=5, expand=True, fill=tk.X)
        ttk.Button(search_frame, text="Cari", command=self.search_menu, bootstyle=INFO).pack(side=tk.LEFT, padx=5)
        
        button_frame = ttk.Frame(self.main_menu_frame)
        button_frame.pack(pady=20)
        
        ttk.Button(button_frame, text="Input Data Akta Kelahiran", command=self.show_input_data, 
                  width=30, bootstyle=PRIMARY).pack(pady=10)
        ttk.Button(button_frame, text="Data Akta Kelahiran", command=self.show_data_akta, 
                  width=30, bootstyle=PRIMARY).pack(pady=10)
        ttk.Button(button_frame, text="Logout", command=self.logout, 
                  width=30, bootstyle=DANGER).pack(pady=10)
    
    def create_input_data_frame(self):
        self.input_data_frame = ttk.Frame(self.root)
        
        ttk.Label(self.input_data_frame, text="INPUT DATA AKTA KELAHIRAN", font=('Helvetica', 16, 'bold')).pack(pady=10)
        
        form_frame = ttk.Frame(self.input_data_frame)
        form_frame.pack(pady=10)
        
        labels = ["Nama Lengkap:", "Tempat Lahir:", "Tanggal Lahir (DD-MM-YYYY):", 
                 "Alamat:", "Nama Ayah:", "Nama Ibu:", "No KK:", "NIK Ayah:", "NIK Ibu:"]
        self.entries = []
        
        for i, label in enumerate(labels):
            ttk.Label(form_frame, text=label).grid(row=i, column=0, padx=5, pady=5, sticky='e')
            entry = ttk.Entry(form_frame)
            entry.grid(row=i, column=1, padx=5, pady=5)
            self.entries.append(entry)
        
        button_frame = ttk.Frame(self.input_data_frame)
        button_frame.pack(pady=10)
        
        ttk.Button(button_frame, text="Simpan", command=self.save_data, bootstyle=SUCCESS).pack(side=tk.LEFT, padx=5)
        ttk.Button(button_frame, text="Kembali", command=self.show_main_menu, bootstyle=SECONDARY).pack(side=tk.LEFT, padx=5)
    
    def create_data_akta_frame(self):
        self.data_akta_frame = ttk.Frame(self.root)
        
        ttk.Label(self.data_akta_frame, text="DATA AKTA KELAHIRAN", font=('Helvetica', 16, 'bold')).pack(pady=10)
        
        # Search bar at the top
        search_frame = ttk.Frame(self.data_akta_frame)
        search_frame.pack(pady=10, fill=tk.X)
        
        ttk.Label(search_frame, text="Cari Nama:").pack(side=tk.LEFT, padx=5)
        self.data_search_entry = ttk.Entry(search_frame)
        self.data_search_entry.pack(side=tk.LEFT, padx=5, expand=True, fill=tk.X)
        ttk.Button(search_frame, text="Cari", command=self.search_data, bootstyle=INFO).pack(side=tk.LEFT, padx=5)
        
        # Sorting options below search bar
        sort_frame = ttk.Frame(self.data_akta_frame)
        sort_frame.pack(pady=5)
        
        ttk.Label(sort_frame, text="Urutkan:").pack(side=tk.LEFT, padx=5)
        ttk.Button(sort_frame, text="Nama (A-Z)", command=lambda: self.sort_data('nama', True), bootstyle=INFO).pack(side=tk.LEFT, padx=2)
        ttk.Button(sort_frame, text="Nama (Z-A)", command=lambda: self.sort_data('nama', False), bootstyle=INFO).pack(side=tk.LEFT, padx=2)
        ttk.Button(sort_frame, text="No KK (0-9)", command=lambda: self.sort_data('no_kk', True), bootstyle=INFO).pack(side=tk.LEFT, padx=2)
        ttk.Button(sort_frame, text="No KK (9-0)", command=lambda: self.sort_data('no_kk', False), bootstyle=INFO).pack(side=tk.LEFT, padx=2)
        
        # Treeview for data display
        columns = ("No", "Nama", "Tempat Lahir", "Tanggal Lahir", "Alamat", "Nama Ayah", "Nama Ibu", "No KK", "NIK Ayah", "NIK Ibu")
        self.tree = ttk.Treeview(self.data_akta_frame, columns=columns, show="headings", height=15)
        
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=100, anchor='center')
        
        self.tree.pack(pady=10, fill=tk.BOTH, expand=True)
        
        # Action buttons
        action_frame = ttk.Frame(self.data_akta_frame)
        action_frame.pack(pady=5)
        
        ttk.Button(action_frame, text="Edit Data", command=self.edit_data, bootstyle=WARNING).pack(side=tk.LEFT, padx=5)
        ttk.Button(action_frame, text="Hapus Data", command=self.delete_data, bootstyle=DANGER).pack(side=tk.LEFT, padx=5)
        ttk.Button(action_frame, text="Kembali", command=self.show_main_menu, bootstyle=SECONDARY).pack(side=tk.LEFT, padx=5)
    
    def show_login(self):
        self.hide_all_frames()
        self.login_frame.pack(pady=100)
        self.login_username_entry.delete(0, tk.END)
        self.login_password_entry.delete(0, tk.END)
    
    def show_signup(self):
        self.hide_all_frames()
        self.signup_frame.pack(pady=50)
        self.signup_username_entry.delete(0, tk.END)
        self.signup_password_entry.delete(0, tk.END)
        self.signup_confirm_password_entry.delete(0, tk.END)
    
    def show_main_menu(self):
        self.hide_all_frames()
        self.main_menu_frame.pack(fill=tk.BOTH, expand=True)
        self.menu_search_entry.delete(0, tk.END)
    
    def show_input_data(self):
        self.hide_all_frames()
        self.input_data_frame.pack(fill=tk.BOTH, expand=True)
        # Clear entries
        for entry in self.entries:
            entry.delete(0, tk.END)
    
    def show_data_akta(self):
        self.hide_all_frames()
        self.data_akta_frame.pack(fill=tk.BOTH, expand=True)
        self.data_search_entry.delete(0, tk.END)
        self.refresh_data_table()
    
    def hide_all_frames(self):
        for frame in [self.login_frame, self.signup_frame, self.main_menu_frame, 
                     self.input_data_frame, self.data_akta_frame]:
            frame.pack_forget()
    
    def login(self):
        username = self.login_username_entry.get()
        password = self.login_password_entry.get()
        
        if not username or not password:
            messagebox.showerror("Error", "Username dan password harus diisi!")
            return
        
        if username in self.users and self.users[username] == password:
            self.current_user = username
            self.show_main_menu()
        else:
            messagebox.showerror("Error", "Username atau password salah!")
    
    def signup(self):
        username = self.signup_username_entry.get()
        password = self.signup_password_entry.get()
        confirm_password = self.signup_confirm_password_entry.get()
        
        if not username or not password or not confirm_password:
            messagebox.showerror("Error", "Semua field harus diisi!")
            return
        
        if password != confirm_password:
            messagebox.showerror("Error", "Password dan konfirmasi password tidak cocok!")
            return
        
        if username in self.users:
            messagebox.showerror("Error", "Username sudah digunakan!")
            return
        
        self.users[username] = password
        messagebox.showinfo("Sukses", "Akun berhasil dibuat! Silakan login.")
        self.show_login()
    
    def logout(self):
        self.current_user = None
        self.show_login()
    
    def save_data(self):
        # Get all entry values
        values = [entry.get() for entry in self.entries]
        
        # Check if all fields are filled
        if all(values):
            new_akta = AktaKelahiran(*values)
            self.data_akta.append(new_akta)
            messagebox.showinfo("Sukses", "Data berhasil disimpan!")
            self.show_main_menu()
        else:
            messagebox.showerror("Error", "Semua field harus diisi!")
    
    def refresh_data_table(self):
        # Clear existing data
        for row in self.tree.get_children():
            self.tree.delete(row)
        
        # Add new data
        for i, akta in enumerate(self.data_akta, 1):
            self.tree.insert("", "end", values=(
                i,
                akta.nama,
                akta.tempat_lahir,
                akta.tanggal_lahir,
                akta.alamat,
                akta.nama_ayah,
                akta.nama_ibu,
                akta.no_kk,
                akta.nik_ayah,
                akta.nik_ibu
            ))
    
    def search_data(self):
        nama_cari = self.data_search_entry.get()
        if not nama_cari:
            messagebox.showerror("Error", "Masukkan nama untuk dicari!")
            return
        
        # Sort data first for binary search
        sorted_list = sorted(self.data_akta, key=lambda x: x.nama.lower())
        
        # Binary search implementation
        low = 0
        high = len(sorted_list) - 1
        found = None
        
        while low <= high:
            mid = (low + high) // 2
            if sorted_list[mid].nama.lower() == nama_cari.lower():
                found = sorted_list[mid]
                break
            elif sorted_list[mid].nama.lower() < nama_cari.lower():
                low = mid + 1
            else:
                high = mid - 1
        
        if found:
            # Highlight the found item in the treeview
            for i, item in enumerate(self.tree.get_children()):
                if self.tree.item(item)['values'][1] == found.nama:
                    self.tree.selection_set(item)
                    self.tree.focus(item)
                    self.tree.see(item)
                    break
            messagebox.showinfo("Hasil Pencarian", f"Data ditemukan:\nNama: {found.nama}\nTempat/Tgl Lahir: {found.tempat_lahir}, {found.tanggal_lahir}")
        else:
            messagebox.showinfo("Hasil Pencarian", "Data tidak ditemukan!")
    
    def search_menu(self):
        keyword = self.menu_search_entry.get()
        if not keyword:
            messagebox.showerror("Error", "Masukkan kata kunci pencarian!")
            return
        
        menu_list = ["Input Data Akta Kelahiran", "Data Akta Kelahiran", "Keluar"]
        found = [menu for menu in menu_list if keyword.lower() in menu.lower()]
        
        if found:
            messagebox.showinfo("Hasil Pencarian", f"Menu ditemukan:\n{'\n'.join(found)}")
        else:
            messagebox.showinfo("Hasil Pencarian", "Menu tidak ditemukan!")
    
    def sort_data(self, key, ascending):
        if key == 'nama':
            # Selection sort by name
            n = len(self.data_akta)
            for i in range(n):
                min_max_idx = i
                for j in range(i+1, n):
                    if (self.data_akta[j].nama.lower() < self.data_akta[min_max_idx].nama.lower()) if ascending else (self.data_akta[j].nama.lower() > self.data_akta[min_max_idx].nama.lower()):
                        min_max_idx = j
                self.data_akta[i], self.data_akta[min_max_idx] = self.data_akta[min_max_idx], self.data_akta[i]
        elif key == 'no_kk':
            # Insertion sort by no_kk
            for i in range(1, len(self.data_akta)):
                key_item = self.data_akta[i]
                j = i - 1
                while j >= 0 and ((self.data_akta[j].no_kk > key_item.no_kk) if ascending else (self.data_akta[j].no_kk < key_item.no_kk)):
                    self.data_akta[j + 1] = self.data_akta[j]
                    j -= 1
                self.data_akta[j + 1] = key_item
        
        self.refresh_data_table()
        order = "Ascending (A-Z)" if (key == 'nama' and ascending) else "Descending (Z-A)" if (key == 'nama' and not ascending) else "Ascending (0-9)" if (key == 'no_kk' and ascending) else "Descending (9-0)"
        messagebox.showinfo("Info", f"Data telah diurutkan berdasarkan {key} - {order}")
    
    def edit_data(self):
        selected_item = self.tree.selection()
        if not selected_item:
            messagebox.showerror("Error", "Pilih data yang akan diedit!")
            return
        
        item = self.tree.item(selected_item)
        values = item['values']
        index = int(values[0]) - 1  # Get index from the No column
        
        edit_window = ttk.Toplevel(self.root)
        edit_window.title("Edit Data Akta Kelahiran")
        edit_window.geometry("500x500")
        
        ttk.Label(edit_window, text="EDIT DATA AKTA KELAHIRAN", font=('Helvetica', 14, 'bold')).pack(pady=10)
        
        akta = self.data_akta[index]
        
        labels = ["Nama Lengkap:", "Tempat Lahir:", "Tanggal Lahir (DD-MM-YYYY):", 
                 "Alamat:", "Nama Ayah:", "Nama Ibu:", "No KK:", "NIK Ayah:", "NIK Ibu:"]
        fields = ['nama', 'tempat_lahir', 'tanggal_lahir', 'alamat', 'nama_ayah', 'nama_ibu', 'no_kk', 'nik_ayah', 'nik_ibu']
        entries = []
        
        form_frame = ttk.Frame(edit_window)
        form_frame.pack(pady=10)
        
        for i, (label, field) in enumerate(zip(labels, fields)):
            ttk.Label(form_frame, text=label).grid(row=i, column=0, padx=5, pady=2, sticky='e')
            entry = ttk.Entry(form_frame)
            entry.insert(0, getattr(akta, field))
            entry.grid(row=i, column=1, padx=5, pady=2, sticky='w')
            entries.append(entry)
        
        def save_changes():
            for entry, field in zip(entries, fields):
                setattr(akta, field, entry.get())
            messagebox.showinfo("Sukses", "Perubahan berhasil disimpan!")
            self.refresh_data_table()
            edit_window.destroy()
        
        button_frame = ttk.Frame(edit_window)
        button_frame.pack(pady=10)
        
        ttk.Button(button_frame, text="Simpan", command=save_changes, bootstyle=SUCCESS).pack(side=tk.LEFT, padx=5)
        ttk.Button(button_frame, text="Batal", command=edit_window.destroy, bootstyle=SECONDARY).pack(side=tk.LEFT, padx=5)
    
    def delete_data(self):
        selected_item = self.tree.selection()
        if not selected_item:
            messagebox.showerror("Error", "Pilih data yang akan dihapus!")
            return
        
        item = self.tree.item(selected_item)
        values = item['values']
        index = int(values[0]) - 1  # Get index from the No column
        
        confirm = messagebox.askyesno("Konfirmasi", f"Apakah Anda yakin ingin menghapus data {values[1]}?")
        if confirm:
            del self.data_akta[index]
            self.refresh_data_table()
            messagebox.showinfo("Sukses", "Data berhasil dihapus!")

if __name__ == "__main__":
    root = ttk.Window(themename="minty")
    app = App(root)
    root.mainloop()