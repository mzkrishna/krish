import random
import string

def generate_random_code(length=8):
    # Letters aur numbers ko mix karke code banayega
    characters = string.ascii_uppercase + string.digits
    code = ''.join(random.choice(characters) for _ in range(length))
    return code

# Example: 8-character ka random code generate karein
print("Your Random Code:", generate_random_code(8))
