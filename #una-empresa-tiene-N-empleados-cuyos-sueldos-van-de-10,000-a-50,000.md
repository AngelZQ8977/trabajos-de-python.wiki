#una empresa tiene N empleados cuyos sueldos van de 10,000 a 50,000 realice un programa que verifique los sueldos de los empleados e informe los sueldos de los empleados e informe cuantos cobran entre 10 y 30mil asi como la nomina de todo el personal
empleado = int(input("¿Cuántos empleados tiene? "))
suma = 0
y = 0

for x in range(empleado):
    sueldo = int(input("¿Cuánto gana mensualmente? "))
    if 10000 <= sueldo <= 30000:
        y += 1
    suma += sueldo

print("Esta es la nómina total: ", suma)
print("Esta es la cantidad de empleados que ganan entre 10k y 30k: ", y)
