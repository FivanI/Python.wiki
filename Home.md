import getpass #Funcion que nos ayudara a manejar las contraseñas
import os
usuarios = {} #Lista con la que se trabajara para guardar a los usuarios
listainfo =[] #Aquì guardaremos los datos que proporcionara el usuario

class InteriorMujeres: #Creamos el objeto 1
	def __init__(self, color, tamaño,precio,tipo):
		self.color=color
		self.tamaño=tamaño
		self.precio=precio  #Atributos del objeto. Los atributos de los demas objetos son los mismos
		self.tipo=tipo

	def nombre(self):
		print(self.tipo)
	def mostrar(self):
		print(self.tipo+" de color "+self.color+" tamaño "+self.tamaño+" con un presio de "+self.precio)
	def compra(self):
		print("Uste a comprado un "+self.tipo)

class InteriorHombres: #Creamos el objeto 2
	def __init__(self, color, tamaño,precio,tipo):
		self.color=color
		self.tamaño=tamaño 
		self.precio=precio
		self.tipo=tipo

	def nombre(self):
		print(self.tipo)
	def mostrar(self):
		print(self.tipo+" de color "+self.color+" tamaño "+self.tamaño+" con un presio de "+self.precio)
	def compra(self):
		print("Uste a comprado un "+self.tipo)

class VestirMujeres: #Creamos el objeto 3
	def __init__(self, color, tamaño,precio,tipo):
		self.color=color
		self.tamaño=tamaño
		self.precio=precio
		self.tipo=tipo

	def nombre(self):
		print(self.tipo)
	def mostrar(self):
		print(self.tipo+" de color "+self.color+" tamaño "+self.tamaño+" con un presio de "+self.precio)
	def compra(self):
		print("Uste a comprado un "+self.tipo)

class VestirHombres: #Creamos el objeto 4
	def __init__(self, color, tamaño,precio,tipo):
		self.color=color
		self.tamaño=tamaño
		self.precio=precio
		self.tipo=tipo

	def nombre(self):
		print(self.tipo)
	def mostrar(self):
		print(self.tipo+" de color "+self.color+" tamaño "+self.tamaño+" con un presio de "+self.precio)
	def compra(self):
		print("Uste a comprado un "+self.tipo)

def tienda(): #Definimos los mètodos de cada uno de los objetos
	prenda1 = InteriorMujeres("Rojo","Mediana","$100.00","T-String")
	prenda2 = InteriorMujeres("Azul","Chica","$600.00","G-String")
	prenda3 = InteriorMujeres("Amarillo","grande","$700.00","Thong")
	prenda4 = InteriorMujeres("Verde","Grande","$650.00","Tanga")
	prenda5 = InteriorHombres("Negro","Chica","$170.00","Briefsl")
	prenda6 = InteriorHombres("Naranja","Mediana","$250.00","Trunks")
	prenda7 = InteriorHombres("Blanco","Grande","$300.00","Jockstrap")
	prenda8 = InteriorHombres("Cafe","Chica","$170.00","Boxes")
	prenda9 = VestirMujeres("Amarillo","Grande","$299.99","Causal")
	prenda10 = VestirMujeres("Rojo","Chica","$499.00","Formal")
	prenda11 = VestirMujeres("Azul","Mediana","$599.00","Formal")
	prenda12 = VestirMujeres("Violeta","Chica","$299.00","Casula")
	prenda13 = VestirHombres("Rojo","Mediana","$599.00","Formal")
	prenda14 = VestirHombres("Blanco","Chica","$699.00","Formal")
	prenda15 = VestirHombres("Azul","Grande","$599.00","Formal")
	prenda16 = VestirHombres("Amarillo","Mediana","$299.00","Casual")
	print("Inventario\n") #Preguntamos al usuario que tipo de objeto quiere escoger
	print("1-Ropa interior de mujer\n2-Ropa interior de hombres\n3-Ropa de vestir(hombres)\n4-Ropa de vestir(mujeres)")

	opc = int(input("Selecciona el tipo de ropa que deseas comprar: "))
	if opc == 1:
		prenda1.nombre()
		prenda2.nombre()
		prenda3.nombre() #Como se escogio la opciò 1, mostramos los objetos correspondientes (solo el nombre)
		prenda4.nombre()
		res = input("¿Desea comprar algo? ")
		if res == "si": #Se pregunta al usuario si desea comprar algo de lo que se mostro
			prenda1.mostrar()
			prenda2.mostrar()
			prenda3.mostrar() #Se muestran las prendas correspondiente con todos sus metodos
			prenda4.mostrar()
			com = input("seleccione el articulo que desea comprar:")
			
		elif res == "no":
			print("Hasta luego")

	if opc == 2:
		prenda5.nombre()
		prenda6.nombre()
		prenda7.nombre() #Como se escogio la opciò 2, mostramos los objetos correspondientes (solo el nombre)
		prenda8.nombre()
		res = input("¿Desea comprar algo? ")
		if res == "si":
			prenda5.mostrar()
			prenda6.mostrar()
			prenda7.mostrar() #Se muestran las prendas correspondientes con todos sus metodos
			prenda8.mostrar()
			com = input("seleccione el articulo que desea comprar:")

	if opc == 3:
		prenda9.nombre()
		prenda10.nombre()
		prenda11.nombre() #Como se escogio la opciòn 3, mostramos los objetos correspondientes (solo el nombre)
		prenda12.nombre()
		res = input("¿Desea comprar algo? ")
		if res == "si":
			prenda9.mostrar()
			prenda10.mostrar()
			prenda11.mostrar() #Se muestran las prendas correspondientes con todos sus metodos
			prenda12.mostrar()
			com = input("seleccione el articulo que desea comprar:")

	if opc == 4:
		prenda13.nombre()
		prenda14.nombre()
		prenda15.nombre() #Como se escogio la opciòn, mostramos los objetos correspondientes (solo el nombre)
		prenda16.nombre()
		res = input("¿Desea comprar algo? ")
		if res == "si":
			prenda13.mostrar()
			prenda14.mostrar()
			prenda15.mostrar() #Se muestran las prendas correspondientes con todos sus metodos
			prenda16.mostrar()
			com = input("seleccione el articulo que desea comprar:")

def username(nombre_usuario): #Esta funciòn verificara que el numbre de usuario tenga los caracteres correctos
	lon = len(nombre_usuario)
	y = nombre_usuario.isalnum() #verifica que sea alfanumerico
	if y == False:
		print("El nombre de usuario solo puede contener letras y numeros")
	if lon < 6:
		print("El nombre de usuario debe de contener al menos 6 caracteres")
	if lon > 12:
		print("El nombre debe de tener menos de 12 caracteres")
	if lon > 5 and lon < 13 and y == True:
		return True

def clave(password): #Esta funciòn lo que hace es verificar que la contraseña tenga los caracteres correctos
	validar = False
	lon = len(password)
	espacio = False
	mayuscula = False
	minuscula = False
	numeros = False
	x = True
	for i in password:
		if i.isspace() == True: #La funcion i.isspace() verifica si la contraseña tiene mayusculas, minusculas y numeros, pero tambien si hay algun espacio
			espacio = True
		if i.isupper() == True:
			mayuscula = True
		if i.islower() == True:
			minuscula = True
		if i.isdigit() == True:
			numeros = True
	if espacio == True:
		print("La contraseña no puede tener espacios")
	else:
		validar = True
	if lon < 10 and validar == True:
		print("La contraseña debe de contener al menos 10 caracteres")
		validar = False
	if mayuscula == True and minuscula == True and numeros == True and validar == True:
		validar = True
	else:
		x = False
	if validar == True and x == False: 
		print("La contraseña elegida no es segura: debe contener letras minúsculas, mayúsculas, números y al menos 1 carácter no alfanumérico")
	if validar == True and x == True:
		print("contraseña creada correctamente")
		return True

a = True #Si la contraseña es creada correctamente el programa mandara un menseje de bienvenida
print("Bienvenido a Tienda Chida\n¿Cuenta usted con una cuenta?\npor favor seleccione una opcion")
while a == True:
	
	eleccion = int(input("1-Crear una cuenta\n2-Ingresar\n3-Salir\n"))

	if eleccion == 1:
		verif = False
		while verif == False:
			os.system("cls")
			print("Registro\nIngrese sus datos")
			user = input("Ingresa nombre de usuario: ")   #llave del diccionario
		    
			if username(user) == True:
				verif = True
		while verif == True:
			password = input("Ingresa contraseña: ") #El usuario ingresaba la contraseña
			if clave(password) == True:
				verif = False
		print("usuario creado correctamente")
		listainfo.append(password)
		os.system("cls")
		print("El usuario a sido registrado, llene todos los campos siguientes")
		name = input("Nombre: ")
		lastname = input("Apellido: ")
		old = input("Edad: ")
		mail = input("Correo electronico: ")
		target = int(input("Numero de targeta: "))
		mailpaypal = input("Correo de paypal: ")
		contraseñapay = input("Contraseña de paypal")
		listainfo.append(name)
		listainfo.append(lastname)
		listainfo.append(mail)
		listainfo.append(target) #Ingresa el usuario a la lista correspondiente todos sus datos
		listainfo.append(mailpaypal)
		listainfo.append(contraseñapay)
		usuarios[user] = listainfo
		os.system("cls")

	elif eleccion == 2:
		os.system("cls")
		print("Ingresar\n")
		b = False
		while (b == False):
			user = input("Ingresa usuario :")
			password = getpass.getpass("Ingresa contraseña: ")     #no va a estar escribir nada en la pantalla, no vayas a salirte pedazo de estupido
			if user in usuarios :
				if usuarios [user][0] == password: #Si la contraseña es correcta el proceso continuara
					print("Bienvenido",user)
					os.system("cls")
					tienda()
					b = True
				else:
					print("Contraseña incorrecta")
					b=False
			else:
				print("El usuario no existe")
				b = True
			

	elif eleccion == 3:
		print("Hasta la proxima, vuelva pronto")
		a = False
	else:
		print("opcion invalida, intente otra vez")

