# guess.py
 import random  number = random.randint(1, 100)  while True:     guess = int(input("Guess: "))      if guess &lt; number:         print("Too small!")     elif guess > number:         print("Too large!")     else:         print("Just right!")         break
