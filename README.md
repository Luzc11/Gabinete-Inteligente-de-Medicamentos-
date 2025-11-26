# Gabinete-Inteligente-de-Medicamentos-
Sistema domótico hospitalario basado en ESP32, diseñado para mejorar la seguridad y condiciones de almacenamiento de medicamentos mediante sensores, actuadores y monitoreo en tiempo real.

Se utilizo

ESP32 (MicroPython)

Telegram Bot API

HTML + JavaScript (Dashboard web)

Sensores:

DHT11 (Temperatura/Humedad)

LDR (Luz)

Reed Switch (Puerta)

PIR HC-SR501 (Movimiento)

Actuadores:

Servo MG995 / SG90

Ventilador 5V + MOSFET IRFZ44N

Buzzer pasivo

LED RGB



Diagrama de Conexiones 
Componente	                 Pin ESP32
DHT11         	               GPIO 15
LDR	                               GPIO 34
Reed Sw               	         GPIO 14
PIR	                                GPIO 26
Buzzer                        	GPIO 27
LED RGB	            18 (R), 19 (G), 21 (B)
Servo                      	GPIO 25
