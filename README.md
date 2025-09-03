# NUMPY-GAMES2
import numpy as np

print("🏏 Welcome to Hand Cricket using NumPy 🏏")
print("Rules: ")
print("1. Both player and computer choose numbers between 1-6")
print("2. If both numbers match → OUT!")
print("3. Otherwise, runs = your chosen number")
print("4. Two innings: You bat first, then computer bats\n")

# Function to play one inning
def play_inning(batting_player):
    score = 0
    while True:
        try:
            player_num = int(input(f"{batting_player} choose a number (1-6): "))
            if player_num not in [1,2,3,4,5,6]:
                print("Invalid! Choose between 1-6.")
                continue
        except:
            print("Invalid input. Please enter a number between 1-6.")
            continue

        comp_num = np.random.randint(1, 7)
        print(f"Computer chooses: {comp_num}")

        if player_num == comp_num:
            print(f"OUT! {batting_player} scored {score} runs\n")
            break
        else:
            score += player_num
            print(f"Score: {score}")
    return score

# First inning - user bats
print("You are batting first!")
user_score = play_inning("You")

# Second inning - computer bats, chasing user_score
print("Computer needs", user_score + 1, "runs to win!")
comp_score = 0
while comp_score <= user_score:
    comp_num = np.random.randint(1, 7)
    try:
        user_num = int(input("Bowl (choose 1-6): "))
        if user_num not in [1,2,3,4,5,6]:
            print("Invalid! Choose between 1-6.")
            continue
    except:
        print("Invalid input. Please enter a number between 1-6.")
        continue

    print(f"Computer plays: {comp_num}")

    if comp_num == user_num:
        print(f"OUT! Computer scored {comp_score} runs\n")
        break
    else:
        comp_score += comp_num
        print(f"Computer score: {comp_score}")

# Final result
if comp_score > user_score:
    print("Computer wins! 🎉")
elif comp_score == user_score:
    print("It's a tie! 🤝")
else:
    print("You win! 🏆")
