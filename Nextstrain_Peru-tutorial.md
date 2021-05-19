# Tutorial
Mayo 19 - 1226 secuencias en GISAID

### Descargar secuencias de GISAID
Las secuencias se encuentran aqui:
https://github.com/quipupe/Nextstrain_Peru/blob/main/gisaid_auspice_input_hcov-19_2021_05_19_14.tar

![image](https://user-images.githubusercontent.com/65085733/118836979-ff687c00-b889-11eb-955b-dbc87d95fd22.png)

Se descargan desde GISAID utilizando la opción `Augur format`. El archivo es un `tar` que se descomprime de la siguiente manera `tar -xvf nombre_del_archivo` y luego se utiliza `unxz *.xz` para descomprimir los archivos generados. Finalmente el archivo de metadata se debe llamar `metadata.tsv` y el archivo de secuencias `sequences.fasta`

![image](https://user-images.githubusercontent.com/65085733/118837222-39d21900-b88a-11eb-9cef-05dbddb6171f.png)

### Modificando los metadatos
La tabla debe ser modificada para que esté lista para ser utilizada por `Augur`.

Primero, revisar la secciòn `division` para conocer si hay typos en la escritura de las regiones dentro del país.

![image](https://user-images.githubusercontent.com/65085733/118840208-cb428a80-b88c-11eb-8e4a-b3929ed7d1f2.png)

En Perú, no hay muchos problemas, pero sí en el caso de Chile y Argentina.
Donde sí se pueden ver estos problemas de entrada de datos en por ejemplo en `submitting_lab`

![image](https://user-images.githubusercontent.com/65085733/118840560-207e9c00-b88d-11eb-990b-f36f5c623339.png)

Prefiero no tener tildes en los nombres así que escribí el siguiente código en R
```
#Elegir la carpeta a utilizar
setwd('/home/lgm-upch/Desktop/coronavirus/Mayo12/Peru/tutorial/')

#Cargar las bibliotecas necesarias, instalarlas primero.
library(dplyr)
library(tidyverse)

#Leer el archivo de metadatos
input<- read.table("metadata.tsv", header = T, sep = "\t", stringsAsFactors = FALSE)
attach(input)

#Cambiar los nombres, esto puede servir para cambiar cualquier tipo de dato
output <- input
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Instituto Nacional de Salud Perú"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Enteropatógenos. Instituto Nacional de Salud del Perú"] <- "Laboratorio de Referencia Nacional de Enteropatogenos. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Instituto Nacional de Salud Peru"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Genómica Microbiana, Universidad Peruana Cayetano Heredia"] <- "Laboratorio de Genomica Microbiana, Universidad Peruana Cayetano Heredia"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular.Instituto Nacional de Salud.Peru"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Instituto Nacional de Salud."] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Instituto Nacional de Salud.Perú"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular. Instituto Nacional de Salud Peru"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Instituto Nacional de Salud Perú."] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnologia y Biologia Molecular.Instituto Nacional de Salud.Perú"] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Infecciones Respiratorias Agudas"] <- "Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica,Instituto Nacional de Salud"] <- "LLaboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "Laboratorio de Referencia Nacional de Biotecnología y Biología Molecular. Centro Nacional de Salud Publica. Instituto Nacional de Salud Peru."] <- "Laboratorio de Referencia Nacional de Biotecnologia y Biología Molecular. Instituto Nacional de Salud del Peru"
output$submitting_lab[output$submitting_lab== "LLaboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica. Instituto Nacional de Salud del Peru"] <- "Laboratorio de Infecciones Respiratorias Agudas. Centro Nacional de Salud Publica. Instituto Nacional de Salud del Peru"

#Cambiar los valores a factores
output$submitting_lab<-factor(output$submitting_lab)

#Obtener una tabla resumen con las frecuencias por cada laboratorio
summary(output$submitting_lab)

#Guardar los metadatos en un nuevo archivo.
write.table(output, file = './metadata2.tsv', quote = F, row.names = F, sep = "\t")
```

Al nuevo archivo de metadatos se le debe agregar al final estas dos líneas que corresponden a dos muestras de China que se utilizarán como outgroup
```
hCoV-19/Wuhan/IPBCAMS-WH-01/2019	betacoronavirus	EPI_ISL_402123	?	2019-12-24	Asia	China	Hubei	Wuhan	Asia	China	Hubei	genome	29899	Human	65	Male	?	B	L	Institute of Pathogen Biology, Chinese Academy of Medical Sciences & Peking Union Medical College	Institute of Pathogen Biology, Chinese Academy of Medical Sciences & Peking Union Medical College	Lili Ren, Jianwei Wang, Qi Jin, Zichun Xiang, Zhiqiang Wu, Chao Wu, Yiwei Liu	https://www.gisaid.org/	?	?	2020-01-11	?
hCoV-19/Wuhan/WH01/2019	betacoronavirus	EPI_ISL_406798	?	2019-12-26	Asia	China	Hubei	Wuhan	Asia	China	Hubei	genome	29866	Human	44	Male	?	B	L	General Hospital of Central Theater Command of People's Liberation Army of China	BGI & Institute of Microbiology, Chinese Academy of Sciences & Shandong First Medical University & Shandong Academy of Medical Sciences & General Hospital of Central Theater Command of People's Liberation Army of China	Weijun Chen, Yuhai Bi, Weifeng Shi and Zhenhong Hu	https://www.gisaid.org/	?	?	2020-01-30	?
```

Estos dos genomas se encuentran en el archivo china.fasta
https://github.com/quipupe/Nextstrain_Peru/blob/main/china.fasta

Para incluir las secuencias en el archivo de secuencias final se utiliza `cat sequences.fasta china.fasta > sequences2.fasta`.

### Crear carpetas y adicionar archivos importantes
```
mkdir auspice
mkdir config
mkdir data
mkdir results
``` 
Los archivos `metadata2.tsv` y `sequences2.fasta` van a la carpeta `data` donde se renombran como `metadata.fasta` y `sequences.fasta`

La carpeta `config` debe tener los archivos `coronavirus.gb ` que es el genoma de referencia, `lat_longs.tsv` con la información de las latitudes y longitudes decimales de cada `division` o país dependiendo de la escala del análisis y `colors.tsv` en el cual se puede afinar los colores identificándolos con un código hexagesimal (HEX). Sin embargo, yo lo dejo vacío para que el programa elija los colores automáticamente.

 
Welcome to the Nextstrain_Peru wiki!
Spike_L452Q,Spike_F490S,Spike_T859N


```
357 sequences


109bp insertion at ref position 0
AAAAAAAAAAAA:
hCoV-19/Peru/LIM-INS-102/2020
ACAATC: hCoV-19/Peru/LAM-HRL-187/2020
CGCAGAGACAGAAGAAA: hCoV-19/Peru/LAM-HRL-235/2020, hCoV-19/Peru/LAM-HRL-224/2020
AAAAAAAAAAAAAAAAAAAAAAAAAAAA:
hCoV-19/Peru/ICA-INS-109/2020
2bp insertion at ref position 28251
TG: hCoV-19/Peru/LIM-INS-813/2020, hCoV-19/Peru/LIM-INS-287/2020,
hCoV-19/Peru/LIM-INS-288/2020, hCoV-19/Peru/LIM-INS-814/2020, 
hCoV-19/Peru/LIM-INS-863/2020, hCoV-19/Peru/LIM-INS-834/2020, 
hCoV-19/Peru/LIM-INS-756/2020, hCoV-19/Peru/LIM-INS-878/2020, 
hCoV-19/Peru/CAL-INS-821/2020, hCoV-19/Peru/CAL-INS-743/2020,
hCoV-19/Peru/un-CDC-2-4070016/2021, hCoV-19/Peru/LIM-UPCH-0360/2020, 
hCoV-19/Peru/LIM-UPCH-0361/2020, hCoV-19/Peru/un-CDC-2-4070031/2021, 
hCoV-19/Peru/LIM-UPCH-0359/2020, hCoV-19/Peru/LIM-UPCH-0312/2020, 
hCoV-19/Peru/LIM-UPCH-0321/2020, hCoV-19/Peru/LIM-UPCH-0318/2020, 
hCoV-19/Peru/un-CDC-2-4070019/2021, hCoV-19/Peru/un-CDC-2-4069942/2021, 
hCoV-19/Peru/LIM-UPCH-0311/2020, hCoV-19/Peru/LIM-UPCH-0357/2020, 
hCoV-19/Peru/LIM-UPCH-0334/2020
4bp insertion at ref position 28262
AACA: hCoV-19/Peru/LIM-INS-175/2021, hCoV-19/Peru/un-CDC-2-4069938/2021
76bp insertion at ref position 29789 
GA: hCoV-19/Peru/JUN-INS-127/2020, hCoV-19/Peru/LAM-INS-171/2020,
hCoV-19/Peru/LIM-INS-098/2020
```