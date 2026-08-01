#BANKING MODEL 


#Dictionary for account data 

accounts = {
    "devansh" : {
        "PIN" : 5555,
        "balance" : 0,
        "history" : [ ]
    },
    "imut" : {
        "PIN" : 4444,
        "balance" : 0,
        "history" : [ ]
    }
}

#Function for handling value errors  

def value_error(value) :
    while True :
       try :
        a = int(input(value))
        return a                
       except ValueError :
        print("Please Try Again !")
 
               
#Function for handling invalid amount

def valid_amount(value) :
    while True :
        a = value_error(value)
        if a >= 0 :
            return a
        else :
            print("Enter a valid amount !")
   
                     
#Function for Limitting no of characters  

def pin_limit(value) :
            while True :
                a = value_error(value)
                b = str(a)      
                if len(b) == 4  :
                    return a 
                else :
                    print("Enter 4 characters only!")
        

#Function to ask for a retry

def retry() :
    while True :
        ask = input("Do you want to retry ? (yes/no) : ").strip().lower()
        if ask == "yes" :
            return True 
        elif ask == "no" :
            return False  
        else :
            pass
                  
                                                            
#LOGIN SCREEN

def log_screen() :
    while True :
        print("——— MINI BANK ———")
        print("\nSelect from the following options :")
        login_option = value_error("1. LOGIN \n2. Create account \n3. Exit \n~ ")
        if login_option == 1 :
            permission, username = login_func()
            return permission, username
        elif login_option == 2 :
            while True :
                account_username = input("Enter a new username : ").strip().lower()
                if account_username in accounts :
                    print("Username already exists")
                else :
                    break 
            account_pin = pin_limit("Enter account's' PIN : ")
            accounts[account_username] = { 
                "PIN" : account_pin,
                "balance" : 0,
                "history" : [ ]
            }
            print("Account created successfully!")
        elif login_option == 3 :
            return "exit", None 

                        
#LOGIN 

def login_func() :
    
#Username
    while True :
        username = input("Enter your Username : ").strip().lower()
        if username in accounts :
            break
        else :
            print("Username not found")
            
#PIN
    attempts = 3    
    while attempts > 0 :
          pin = pin_limit(f"Please enter your :4 digit PIN code (attempts left - {attempts}) : ")
          if accounts[username]["PIN"] == pin :
            print("Correct PIN ! ")
            permission = "login"
            break 
          else :
            attempts -= 1
            if attempts != 0 :
                print("Incorrect PIN ! \nTry again !!")  
            else :
                permission = "blocked"
                break       
    return permission, username
   
     
#MENU

def menu_func(username) :
    user = accounts[username]
    print("\n––– MENU –––")
    while True:
        print("\nSELECT FROM THE FOLLOWING OPTIONS :- ")
        option= value_error("1. CHECK BALANCE \n2. DEPOSIT MONEY \n3. WITHDRAW MONEY \n4. TRANSFER MONEY \n5. TRANSACTION HISTORY \n6. CHANGE PIN \n7. LOG OUT \n8. EXIT \n~ ")

#balance        
        if option==1 :
            print(f'BALANCE: {user["balance"]}')
        
#deposit        
        elif option==2 :
            deposit = valid_amount("How much do you want to deposit: ")
            user["balance"] += deposit
            print("Transaction successful")
            user["history"].append(f"Deposited - ₹{deposit} ")

#withdraw                                                
        elif option==3 :
            withdraw = valid_amount("How much do you want to withdraw: ")
        
            if withdraw <= user["balance"] :
                user["balance"] -= withdraw
                print("Transaction successful")
                user["history"].append(f"Withdrawn - ₹{withdraw} ")
            
            else :
                print("Insufficient funds")
                user["history"].append(f"Transaction cancelled due to insufficient funds")
 
#transfer
        elif option == 4 :
            while True :
                recipient = input("Enter username of recipient : ").strip().lower()
                if recipient in accounts :
                    if recipient != username :
                        reciever = accounts[recipient]                        
                        transfer_amount = valid_amount("Enter amount : ")
                        if transfer_amount <= user["balance"] :
                            user["balance"] -= transfer_amount
                            user["history"].append(f"Transferred ₹{transfer_amount} to {recipient}")
                            reciever["balance"] += transfer_amount
                            reciever["history"].append(f"Recieved ₹{transfer_amount} from {username}")
                            print("Transaction Successful")
                            break
                        else :
                            print("Insufficient funds")
                            user["history"].append("Money transfer failed due to insufficient balance")
                            if retry() == True :
                                pass
                            else :
                                break 
                    else :
                        print("Can't transfer money to yourself")
                        if retry() == True :
                            pass
                        else :
                            break
                else :
                    print("Recipient not found")
                    if retry() == True :
                        pass
                    else :
                        break       
                    
#history                       
        elif option == 5 :
            print("\n———TRANSACTION HISTORY———") 
            if len(user["history"]) == 0 :
                print ("No Transactions done yet !")
            else :
                a = 1
                for transaction in user["history"] :
                    print(f'{a}. {transaction}')
                    a += 1       

#change pin                                        
        elif option == 6 :
             while True :
                 old_pin = pin_limit("Enter your OLD PIN : ")
                 if old_pin == user["PIN"] :
                         while True :
                             new_pin = pin_limit("Enter NEW PIN : ")
                             confirm_pin = pin_limit("Confirm PIN : ")
                             if new_pin == confirm_pin :
                                 user["PIN"] = new_pin
                                 user["history"].append(f"PIN changed successfully")
                                 print("PIN changed successfully ! ")
                                 break
                             else :
                                 print("Try again !")
                         break 
                 else :
                        print("Incorrect pin !")

#log out                                                
        elif option == 7 :
            confirmation = input("Confirm log out ? : ").strip().lower()
            if confirmation == "yes" :
                print("Logged out \n")
                return "logout"
            else :
               continue 
                          
#exit            
        elif option == 8 :
             return "exit"      
         
        else :
             print("Please choose between 1-8 only !")
   
            
#Control system
while True :
    permission, username = log_screen()  
    if permission == "login" :
        body = menu_func(username)
        if body == "logout" :
            pass
        elif body == "exit" :
            print("Thanks for using MINI BANK")
            break             
    elif permission == "blocked" : 
        print("Account blocked")  
        break
    elif permission == "exit" :
        print("Thanks for using MINI BANK")
        break
                                      