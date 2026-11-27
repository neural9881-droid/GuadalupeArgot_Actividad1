# GuadalupeArgot_Actividad1
Anexo codigo de actividad 1


#include <iostream>

int main (){
    int edad;
    int nombre; 

    std::cout << "Ingrese su edad: ";
    std::cin >> edad;
    std::cout << "Ingresa tu nombre ";
    std::cin >> nombre;

    if (edad > 18) {
        std::cout << "Bienbenido, eres mayor de edad." << std::endl;
    } else if (edad < 18){
        std::cout << "Bienvenido, eres menor de edad." << std::endl;
    } else {
        std::cout  << "Felicidades, Tienes exactamente 18 años" << std::endl;
    }

    return 1;
}
