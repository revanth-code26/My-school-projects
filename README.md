# My-school-projects
# IIT Kanpur Cybersecurity Portfolio
Hello! I am Revanth, a Class 12 student with a 95 percentile in JEE Mains (OBC). I am highly passionate about pursuing the B.Cyber program at IIT Kanpur.

### My Computer Science Project (Python Encryption Tool)
Below is a simple Python script I created. It is a Caesar Cipher tool that takes a string of text and safely encrypts it by shifting characters, which is a foundational concept in cryptography and security.

```python
def simple_cipher(text, shift=3):
    result = ""
    for char in text:
        if char.isalpha():
            start = ord('A') if char.isupper() else ord('a')
            result += chr((ord(char) - start + shift) % 26 + start)
        else:
            result += char
    return result

message = "HELLO IIT KANPUR"
print("Original Text:", message)
print("Encrypted Text:", simple_cipher(message))
```
