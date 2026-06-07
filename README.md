# -LIBRARY-MANAGEMENT-SYSTEM-
import os
from datetime import datetime


"""
========= LIBRARY MANAGEMENT SYSTEM =========

1. Add Book
2. View Books
3. Search Book
4. Issue Book
5. Return Book
6. Delete Book
7. View Issued Books
8. Exit

=============================================
"""


# ================= ADD BOOK =================

def add_book():

    name = input("Enter Book Name :- ")

    status = "Available"

    current_time = datetime.now()

    date = current_time.strftime("%d-%m-%Y")
    time = current_time.strftime("%H:%M:%S")

    with open("bookh.txt", "a") as file:

        file.write("Book :" + name + "\n")
        file.write("Status :" + status + "\n")
        file.write("Date :" + date + "\n")
        file.write("Time :" + time + "\n")
        file.write("-----------------\n")

    print("Book Added Successfully")


# ================= VIEW BOOK =================

def view_book():

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            print(file.read())

    else:

        print("File Not Available")


# ================= SEARCH BOOK =================

def search_book():

    search = input("Enter Book Name :- ")

    found = False

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            data = file.readlines()

            for i in range(len(data)):

                if data[i].strip().lower() == f"Book :{search}".strip().lower():

                    print(data[i])
                    print(data[i+1])
                    print(data[i+2])
                    print(data[i+3])
                    print(data[i+4])

                    found = True

        if found == False:

            print("Book Not Found")

    else:

        print("File Not Found")


# ================= ISSUE BOOK =================

def issue_book():

    

    book = input("Enter Book Name :- ")

    found = False

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            data = file.readlines()

            for i in range(len(data)):

                if data[i].strip().lower() == f"Book :{book}".strip().lower():


                    if data[i+1].strip() == "Status :Issued":
                            
    
                            print("Book Already Issued")

                            found = True

                            break


                    data[i+1]= "Status :Issued\n"


                    print("Book Issued")
                    

                    found = True

                    break

        if found == False:

            print("Book Not Found")

        with open("bookh.txt", "w") as file:

            file.writelines(data)

    else:

        print("File Not Found")


# ================= RETURN BOOK =================

def return_book():

    return_book = input("Enter Book Name :- ")

    found = False

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            data = file.readlines()

        for i in range(len(data)):

            if data[i].strip().lower() == f"Book :{return_book}".strip().lower():

                data[i+1] = "Status :Available\n"

                print("Book Returned")

                found = True

                break

        if found == False:

            print("Book Not Found")

        with open("bookh.txt", "w") as file:

            file.writelines(data)

    else:

        print("File Not Found")


# ================= DELETE BOOK =================

def delete_book():

    deleteb = input("Enter Book Name :- ")

    found = False

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            data = file.readlines()

        with open("bookh.txt", "w") as file:

            skip = False

            for line in data:

                if f"Book :{deleteb}".strip().lower() in line.strip().lower():

                    skip = True

                    found = True

                    print("Book Deleted")

                    continue

                elif line.strip() == "-----------------":

                    if skip:

                        skip = False

                        continue

                if not skip:

                    file.write(line)

        if found == False:

            print("Book Not Found")

    else:

        print("File Not Found")


# ================= VIEW ISSUED BOOKS =================

def issue_book_view():

    if os.path.exists("bookh.txt"):

        with open("bookh.txt", "r") as file:

            data = file.readlines()

            found = False

            for i in range(len(data)):

                if data[i].startswith("Book :"):

                    if data[i+1].strip() == "Status :Issued":

                        print(data[i])
                        print(data[i+1])
                        print(data[i+2])
                        print(data[i+3])
                        print(data[i+4])

                        found = True

            if found == False:

                print("No Issued Books")

    else:

        print("File Not Found")


# ================= MAIN CODE =================
while True:
    

     print("""
========= LIBRARY MANAGEMENT SYSTEM =========

1. Add Book
2. View Books
3. Search Book
4. Issue Book
5. Return Book
6. Delete Book
7. View Issued Books
8. Exit

=============================================
""")
     choice=int(input("Enter your choice :-"))
      

     if choice == 1:
            add_book()
     elif choice ==2:
           view_book()
     elif choice ==3:
           search_book()
     elif choice == 4:
           issue_book()
     elif choice == 5:
           return_book()
     elif choice == 6:
           delete_book()
     elif choice == 7:
            issue_book_view()
     elif choice == 8:
          print("Exit...!")
          exit()
    
     else:
            print("number is invalide")
