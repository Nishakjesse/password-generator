# password-generator
helps generate password in sequence,alphabets first then numbers and followed by special characters
import random
print("welcome to the password generator")
alphabets =["A","B","C","D","E","F","G","H","I","J","K","L","M","N","O","P""Q""R""S""T""U""V""W""X""Y""Z"       'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't','u', 'v', 'w', 'x', 'y','z'] 
numbers=["1","2","3","4","5","6","7","8","9"]
characters=["£","%","&"]
number_alphabets=int(input("how many alphabets will you want in the password?"))
number_numbers=int(input("how many numbers will you want in the password?"))
number_characters=int(input("how many characters will you want in the password?"))
password=""
for alpha in range(1,number_alphabets+1):
  password+=random.choice(alphabets)
for num in range(1,number_numbers+1):
  password+=random.choice(numbers)
for char in range(1,number_characters+1):
  password+=random.choice(characters)
  print(password)
