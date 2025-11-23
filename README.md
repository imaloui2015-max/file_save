# file_save
how to save in file using python file's name ("name.txt")
name = input("Enter your name: ")

file = open("name.txt")
file.write("Hallo {name}\n")
file.close()
