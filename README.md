




import os
list_info = []
while True:
    system = os.system("cls")
    print("1. add contact")
    print("2. show contacts")
    print("3. search contact")
    print("4. exit")
    choice = input("enter your choice: ")
    if choice == "1":
        name = input("name ra vared konid: ")
        while True:
            if name == "" or name.isspace() == True:
                os.system("cls")
                print("name ra sahih vared konid.")
                name = input("name: ")
            else:
                print("name sabt shod.")
                break
        phone = input("phone ra vared konid: ")
        while True:
            if phone == "" or phone.isspace() == True:
                print("phone ra sahih vared konid.")
                phone = input("phone: ")
            elif len(phone) == 11 and phone.isdigit() == True and phone.startswith("09"):
                print("phone sabt shod.")
                break
            else:
                print("phone ra sahih vared konid.")
                phone = input("phone: ")
        list_info.append([name, phone])
        print("contact ba movafaghiat sabt shod.")
    elif choice == "2":
        print("phone book:")
        for contact in list_info:
            print("name:", contact[0])
            print("phone:", contact[1])
            print("----------------")
    elif choice == "3":
        search_name = input("name ra baraye search vared konid: ")
        for contact in list_info:
            if contact[0] == search_name:
                print("name:", contact[0])
                print("phone:", contact[1])
                break
        else:
            print("contact peyda nashod.")
    elif choice == "4":
        print("barname tamam shod.")
        break
    else:
        print("lotfan gozine sahih ra vared konid")
        
        print("lotfan gozine sahih ra entekhab konid.")

