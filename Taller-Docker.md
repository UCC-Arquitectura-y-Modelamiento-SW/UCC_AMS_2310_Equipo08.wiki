# Taller Docker
## **Paso 1:   Instalar e iniciar Docker**

Se ingresa con permisos de root 
 
![image](https://user-images.githubusercontent.com/128205413/226207459-284a8851-bbf8-4447-a7b2-8ac3c3b2b399.png)

Instalación de docker
![image](https://user-images.githubusercontent.com/128205413/226207617-1e22cf68-738c-4cf2-b489-2d2dee3fc00e.png)

Verificación del servidor y bajar imagen de Ubuntu 18.04
![image](https://user-images.githubusercontent.com/128205413/226207675-37fbe631-767b-4e4c-a450-0265b0aa61f5.png)

Crear el container con Docker
![image](https://user-images.githubusercontent.com/128205413/226207710-c5228861-1288-41bb-9761-2d66d33b0c0a.png)

Estado del container
![image](https://user-images.githubusercontent.com/128205413/226207910-3e8c3710-f467-4745-bdeb-9059d27f0b35.png)

Volvemos a iniciar el Docker
![image](https://user-images.githubusercontent.com/128205413/226207915-2a5701c9-7905-4c3a-a8a6-11b4685e0041.png)
 
Detenemos el container
![image](https://user-images.githubusercontent.com/128205413/226207932-8eeeb573-19cc-4aee-a773-c25412584e50.png)

Eliminar y borrar el container
![image](https://user-images.githubusercontent.com/128205413/226207940-8175a951-b028-40d6-a541-75bc1b7b4dc7.png)



## **Paso 2:   Acceso público a container**

Creación de la máquina virtual con Ubuntu 
![image](https://user-images.githubusercontent.com/128205413/226208113-228caed9-bfa8-44c1-8d8f-1611ab40d44a.png)

Actualización del repositorio de Ubuntu
![image](https://user-images.githubusercontent.com/128205413/226208126-d94b502d-ac01-4998-a297-205edcea6f9e.png)

Instalación de Apache e iniciarlo
![image](https://user-images.githubusercontent.com/128205413/226208147-5fcdd0af-4a26-4d80-ac12-7d9a6e8c00fd.png)

Ip de la máquina virtual
![image](https://user-images.githubusercontent.com/128205413/226208220-03a8d360-b537-4815-aa2f-bc4f6d55a5ff.png)

 

## **Paso 3:   Creación de imágenes de containers con Dockfiles**

Crear el Dockerfile e index.html
![image](https://user-images.githubusercontent.com/128205413/226208233-103cc32f-5070-4303-8059-87f89f7d1096.png)
![image](https://user-images.githubusercontent.com/128205413/226208262-17a5c7b7-27c1-4526-9977-061b0abd305e.png)

Ingresar a Docker Hub
![image](https://user-images.githubusercontent.com/128205413/226208292-ef757348-c9db-4e47-9dd9-9906d818876c.png)

Construcción de la imagen
![image](https://user-images.githubusercontent.com/128205413/226208307-5628f6cf-f746-41c1-a7c7-cb4c233197ef.png)

Tagueamos la imagen local
![image](https://user-images.githubusercontent.com/128205413/226208352-c31d9e1b-493f-48a1-afc0-07ca0a87fafb.png)

Subir la imagen al repositorio
![image](https://user-images.githubusercontent.com/128205413/226208357-9e88bc30-e459-49be-8d73-e4f6e2020358.png)

Utilizar la imagen creada y monitoreo
![image](https://user-images.githubusercontent.com/128205413/226208380-008f26a1-0dfd-40da-9e7c-b5c4c9208a71.png)
![image](https://user-images.githubusercontent.com/128205413/226208385-dc8a9af7-7a5a-400b-aafd-8950f99b0ccc.png)


## **4.	Uso de Docker Compose**


Descargar Docker Compose e instalarlo
![image](https://user-images.githubusercontent.com/128205413/226208405-12c753fd-24ed-41f9-9a90-729ec51d5c09.png)
![image](https://user-images.githubusercontent.com/128205413/226208423-b85e96d0-760c-4273-a072-3f530be2d9f6.png)
![image](https://user-images.githubusercontent.com/128205413/226208438-b5a5b3d9-c255-40d5-96fb-5bd988f3f330.png)
![image](https://user-images.githubusercontent.com/128205413/226208447-094f8bf8-d720-4332-94e1-98e665117dd9.png)

Permisos, ubicación y acceso
![image](https://user-images.githubusercontent.com/128205413/226208459-1564362b-427e-4bbe-895d-71230730c21e.png)

Creación del archivo
![image](https://user-images.githubusercontent.com/128205413/226208473-894f34fb-c650-43d3-9349-b3c7df35897f.png)

**Paso 3: administrar el archivo**

Ejecución del comando dentro de la carpeta que contiene el archivo 
![image](https://user-images.githubusercontent.com/128205413/226208490-102ddb4c-fbe5-430f-b85b-92d2e6777fb1.png)

Verificar si fueron creados exitosamente, para esto ejecuta:
![image](https://user-images.githubusercontent.com/128205413/226208502-56844c32-9d81-4af9-9890-b9392b56584e.png)

Detener los containers
![image](https://user-images.githubusercontent.com/128205413/226208509-4fdd2cdf-521f-480a-bf02-365770e9ec7e.png)

