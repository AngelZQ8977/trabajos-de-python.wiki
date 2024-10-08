#progrma que permite la carga de 10 valores por teclado y nos muestre posteriormente la suma de los valores inggresados y su perimetro 

x=1
suma=0
while x<=10:
  valor=int (input("ingrese un numero entero: "))
  suma= suma+valor
  x= x+1

  promedio= suma/10
  
print("la suma es: ",suma)
print("el promedio es: ",promedio)
  
