# BOOK-MANAGEMENT-SYSTEM
import tkinter as tk
from tkinter import ttk, messagebox
import mysql.connector

# ================= DATABASE CONNECTION ===================
def connect_db():
    try:
        conn = mysql.connector.connect(
            host="localhost",
            user="root",          # 🔹 Change if your MySQL username is different
            password="Aditya@10",          # 🔹 Add your MySQL password if any
            database="book_management"
        )
        return conn
    except mysql.connector.Error as err:
        messagebox.showerror("Database Error", f"Error connecting to MySQL: {err}")
        return None


# ================= FUNCTION DEFINITIONS ===================
def fetch_books():
    """Fetch and display all books from the database"""
    conn = connect_db()
    if conn:
        cursor = conn.cursor()
        cursor.execute("SELECT * FROM books")
        rows = cursor.fetchall()
        book_table.delete(*book_table.get_children())
        for row in rows:
            book_table.insert("", tk.END, values=row)
        conn.close()


def add_book():
    """Add a new book to the database"""
    title = title_entry.get()
    author = author_entry.get()
    genre = genre_entry.get()
    price = price_entry.get()
    quantity = quantity_entry.get()
    year = year_entry.get()
    publisher = publisher_entry.get()

    if not (title and author and genre and price and quantity and year and publisher):
        messagebox.showwarning("Input Error", "All fields are required!")
        return

    try:
        conn = connect_db()
        cursor = conn.cursor()
        cursor.execute(
            "INSERT INTO books (title, author, genre, price, quantity, year_publishing, publisher_name) VALUES (%s, %s, %s, %s, %s, %s, %s)",
            (title, author, genre, price, quantity, year, publisher)
        )
        conn.commit()
        conn.close()
        messagebox.showinfo("Success", "Book added successfully!")
        fetch_books()
        clear_fields()
    except Exception as e:
        messagebox.showerror("Error", f"Error adding book: {e}")


def delete_book():
    """Delete selected book"""
    selected = book_table.focus()
    if not selected:
        messagebox.showwarning("Selection Error", "Please select a book to delete.")
        return

    values = book_table.item(selected, "values")
    book_id = values[0]

    conn = connect_db()
    cursor = conn.cursor()
    cursor.execute("DELETE FROM books WHERE book_id = %s", (book_id,))
    conn.commit()
    conn.close()
    messagebox.showinfo("Deleted", "Book deleted successfully.")
    fetch_books()


def clear_fields():
    """Clear input fields"""
    for entry in [title_entry, author_entry, genre_entry, price_entry, quantity_entry, year_entry, publisher_entry]:
        entry.delete(0, tk.END)


# ================== GUI SETUP ==================
root = tk.Tk()
root.title("📚 Book Management System")
root.geometry("1200x700")  # Bigger window size
root.config(bg="#f8f9fa")

title_label = tk.Label(root, text="Book Management System", font=("Arial", 22, "bold"), bg="#f8f9fa", fg="#212529")
title_label.pack(pady=10)

# ---- Form Frame ----
form_frame = tk.LabelFrame(root, text="Book Details", font=("Arial", 13, "bold"), bg="#f8f9fa", padx=10, pady=10)
form_frame.pack(fill="x", padx=20, pady=10)

labels = ["Title", "Author", "Genre", "Price", "Quantity", "Year Published", "Publisher Name"]
entries = []
for i, label_text in enumerate(labels):
    tk.Label(form_frame, text=label_text + ":", bg="#f8f9fa", font=("Arial", 11)).grid(row=i // 2, column=(i % 2) * 2, padx=10, pady=6, sticky="w")
    entry = tk.Entry(form_frame, width=30, font=("Arial", 11))
    entry.grid(row=i // 2, column=(i % 2) * 2 + 1, padx=10, pady=6)
    entries.append(entry)

title_entry, author_entry, genre_entry, price_entry, quantity_entry, year_entry, publisher_entry = entries

# ---- Buttons ----
button_frame = tk.Frame(root, bg="#f8f9fa")
button_frame.pack(pady=10)

tk.Button(button_frame, text="Add Book", command=add_book, bg="#198754", fg="white", font=("Arial", 11, "bold"), width=15).grid(row=0, column=0, padx=15)
tk.Button(button_frame, text="Delete Book", command=delete_book, bg="#dc3545", fg="white", font=("Arial", 11, "bold"), width=15).grid(row=0, column=1, padx=15)
tk.Button(button_frame, text="Clear Fields", command=clear_fields, bg="#0d6efd", fg="white", font=("Arial", 11, "bold"), width=15).grid(row=0, column=2, padx=15)
tk.Button(button_frame, text="Refresh List", command=fetch_books, bg="#fd7e14", fg="white", font=("Arial", 11, "bold"), width=15).grid(row=0, column=3, padx=15)

# ---- Table Frame ----
table_frame = tk.Frame(root, bg="#f8f9fa")
table_frame.pack(pady=15, fill="both", expand=True)

columns = ("Book ID", "Title", "Author", "Genre", "Price", "Quantity", "Year Published", "Publisher Name")
book_table = ttk.Treeview(table_frame, columns=columns, show="headings", height=15)

for col in columns:
    book_table.heading(col, text=col)
    book_table.column(col, width=140, anchor="center")

book_table.pack(fill="both", expand=True)

# ---- Scrollbars ----
scroll_x = ttk.Scrollbar(table_frame, orient="horizontal", command=book_table.xview)
scroll_y = ttk.Scrollbar(table_frame, orient="vertical", command=book_table.yview)
book_table.configure(xscrollcommand=scroll_x.set, yscrollcommand=scroll_y.set)
scroll_x.pack(side="bottom", fill="x")
scroll_y.pack(side="right", fill="y")

# ---- Initial Data Load ----
fetch_books()

root.mainloop()
