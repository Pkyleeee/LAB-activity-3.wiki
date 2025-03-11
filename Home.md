Welcome to the LAB-activity-3 wiki!

#https://youtube.com/shorts/422CwPcsv-k?si=XGDJtOsH0L18CeKE

#Cabrera, Princess Kyle Denise T.
#12-BSCE-02

while True:
	user = input("please enter your fucking age(or type 'exit' to quit): ")
	
	if user =="exit":
		print("Goodbye earth!")
		break
		
	try:
		age = int(user)
		
		if age <=0:
			print("Invalid age. please enter a non-negative number.")
		elif age <=12:
			print(f"Age = You are a Child.")
		elif age <=19:
			print(f"Age = You are a Teen.")
		elif age <=64:
			print(f"Age = You are an Adult.")
		else:
			print(f"Age = You are a Senior.")
			
	except:
		print("invalid input. Please enter a valid number or type 'exit' to quit.")