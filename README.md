def rock_paper_scissor(num1, num2, bit1, bit2):
    p1 = int(num1[bit1]) % 3
    p2 = int(num2[bit2]) % 3
    choice1 = player_one[p1]
    choice2 = player_two[p2]
    if choice1 == choice2:
        print("Draw")
    elif (choice1 == "Rock" and choice2 == "Scissor") or \
         (choice1 == "Paper" and choice2 == "Rock") or \
         (choice1 == "Scissor" and choice2 == "Paper"):
        print("Player One Wins!!")
    else:
        print("Player Two Wins!!")

player_one = {0: "Rock", 1: "Paper", 2: "Scissor"}
player_two = {0: "Rock", 1: "Paper", 2: "Scissor"}

while True:
    num1 = input("Player One, enter your choice (number string): ")
    num2 = input("Player Two, enter your choice (number string): ")
    bit1 = int(input("Player One, enter the secret bit position: "))
    bit2 = int(input("Player Two, enter the secret bit position: "))
    rock_paper_scissor(num1, num2, bit1, bit2)
    ch = input("Do you want to continue? y/n: ")
    if ch.lower() == 'n':
        break
