# Number_Guessing_Game#Number Guessing Game
import random

def number_guessing_game(min_num=1, max_num=100):
    secret_number = random.randint(min_num, max_num)
    attempts = 7
    print(f"I have selected a number between {min_num} and {max_num}. You have {attempts} attempts to guess it!")
    
    for attempt in range(1, attempts + 1):
        try:
            guess = int(input(f"Attempt {attempt}/{attempts}. Enter your guess: "))
        except ValueError:
            print("Invalid input. Please enter a valid integer.")
            continue
            
        if guess < min_num or guess > max_num:
            print(f"Invalid input: {guess} is out of range! Please stay between {min_num} and {max_num}.")
        elif guess < secret_number:
            print("Too Low. User should try a higher number.")
        elif guess > secret_number:
            print("Too High. User should try a lower number.")
        else:
            print(f"Congratulations! You guessed the number {secret_number} in {attempt} attempts!")
            return
            
    print(f"Game Over! You've used all attempts. The correct number was {secret_number}.")

# Run the game
number_guessing_game(1, 100)
