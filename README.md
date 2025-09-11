# Mypythonproject123
def show_balance(balance):
print("**********")
print(f"Your balance is {balance:.2f}")
print ("**********")
def deposit (balance):
print("**********")
def deposit (balance):
print("**********")
amount =float(input("enter an amount to be deposided"))
balance +=amount print(f"${amount:.2f} has been deposited")
print("**********")
return balance
def withdraw(balance):
print("***********")
amount= float (input ("enter an amount to be withdrawn:"))
If amount>balance:
print("Insufficient funds")
else:
balance ==amount print (F"${amount:.2f} has been withdrawn") 
print("***********")
return balance
def main():
balance=0.0
is_running= True 
while is __running
print("**********")
print("Banking program")
print("**********")
print(1.Show Balance")
print(2."Deposit")
print(3."Withdraw")
print(4."exit")
print("**********")
choice = input ("Enter your choice(1-4):")
If choice=="1":
show__balance(balance)
elif choice=="2":
balance =deposit (balance)
elif choice=="3":
balance =Withdraw(balance)
elif choice =="4":
is__running =false print("Thanks your for using our banking program")
else:
print("Invalid choice, please try again")
main()
