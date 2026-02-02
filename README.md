# python_dict
problems
"02/02/2026"
student = {
    "name": "Ravi",
    "age": 20,
    "course": "Python",
    "marks": 85
}

"1. Add a new key 'city' with value 'Hyderabad'."
student["city"]="Hyderabad"
print(student)

"2. Add a key 'email' with any email address."
student["email"]={"place":"garladinne",
                  "dno": 22401
                  }
print(student)

"3. Add a key 'phone' with value 9876543210."
student["phone"]=9876543210
print(student)

"4.Add keys 'college' and 'year' in one statement."
student.update({"college":"jnuta","year":4})

"5.Print the value of the key 'name'."
print(student["name"])

"6.Print the value of the key 'marks'."
print(student["marks"])

"7.Print all keys in the dictionary."
print(student.keys())

"8.Print all values in the dictionary."
print(student.values())

"9.Update the value of 'marks' to 90."
student["marks"]=90
print(student)

"10. Increase the value of 'age' by 1."
student["age"]+=1
print(student)

"11. Change the value of 'course' to 'Data Science'."
student["course"]="data science"
print(student)

"12.Remove the key 'email' using pop()."
student.pop("email")
print(student)

"13. Remove the last inserted key-value pair using popitem()."
student.popitem()
print(student)

"14. Clear the entire dictionary."
student.clear()
print(student)
