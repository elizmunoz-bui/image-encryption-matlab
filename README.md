# Cifrado Óptico de Imágenes mediante Máscaras de Fase en el Dominio de Fourier (MATLAB) 🔐🌀

Este proyecto implementa un sistema avanzado de **criptografía visual** y procesamiento digital de señales en **MATLAB**. El algoritmo cifra una imagen transformándola al dominio de la frecuencia mediante la **Transformada Rápida de Fourier 2D ($2D\text{-FFT}$)**, alterando su espectro con una máscara de fase compleja y evaluando la robustez del sistema frente a ataques de clave parcial (máscaras falsas).

---

### 📈 Metodología y Flujo del Algoritmo

El sistema recrea de forma digital un esquema de encriptación óptica de doble máscara de fase:

1. **Análisis de Frecuencias:** Se extrae el plano rojo de la imagen original (`Gus.jpg`) y se calcula su espectro de Fourier descentrado y centrado (`fftshift`).
2. **Cifrado por Máscara de Fase:** Se genera una función de fase aleatoria compleja (`CrearMascara`). Al multiplicar el espectro centrado por esta máscara, la información espacial se dispersa uniformemente, resultando en una imagen cifrada con apariencia de ruido blanco gaussiano al aplicar la transformada inversa (`ifft2`).
3. **Criptoanálisis y Robustez (Ataque de Clave Parcial):** Se diseña un experimento de seguridad donde se genera una "máscara falsa" que solo posee información legítima en una ventana de $281 \times 281$ píxeles (equivalente a solo un **$7.46\%$** del tamaño total de la clave). 
4. **Desencriptación:** Se demuestra que la recuperación exacta solo ocurre al multiplicar por la conjugada compleja exacta de la clave (`conj(Mask)`). El uso de la máscara recortada devuelve una "Desencriptada falsa" ilegible, probando la alta sensibilidad del algoritmo.

---

### 💻 Código Fuente Completo (`encriptacion.m`)

```matlab
clc; clear all; close all;

% 1. Carga e isolación del plano cromático
TI = imread('Gus.jpg');
IR = TI(:,:,1); 
figure, imshow(IR); title('Imagen Original (Plano Rojo)');

% 2. Transformada de Fourier y escalado logarítmico para visualización
FT_I = fft2(IR); 
FT_IS = fftshift(FT_I); 
MFT_IS = abs(FT_IS); 
FT_ISlog = log(MFT_IS + 1); 
figure, imagesc(FT_ISlog), colormap gray; title('Espectro de Fourier (Log)'); axis off;

% 3. Proceso de Encriptación con Máscara de Fase
Mask = CrearMascara(IR);
MMask = abs(real(Mask));
figure, imshow(MMask); title('Máscara de Cifrado');

E_IR = FT_IS .* Mask; % Distorsión espectral
I_E = ifft2(E_IR);    % Retorno al dominio espacial
figure, imagesc(abs(I_E)), colormap gray; title('Imagen Encriptada (Ruido)'); axis off;

% 4. Construcción de Máscara Parcial (Falsa - 7.46% de información)
[rows, cols] = size(IR);
x_start = 1; y_start = 1;
x_end = x_start + 280; y_end = y_start + 280;

imagen_blanca = zeros(rows, cols);
imagen_blanca(y_start:y_end, x_start:x_end) = Mask(y_start:y_end, x_start:x_end);

% 5. Desencriptación Correcta (Clave Completa)
FT_E = fft2(I_E); 
FT_ESM = FT_E .* conj(Mask);
ID = ifft2(FT_ESM);
figure, imagesc(abs(ID)), colormap gray; title('Desencriptación Exitosa'); axis off;

% 6. Intento de Desencriptación con Clave Parcial (Falsa)
MMask2 = abs(real(imagen_blanca));
figure, imshow(MMask2); title('Máscara Parcial / Falsa');

FT_E2 = fft2(I_E);
FT_ESM2 = FT_E2 .* conj(imagen_blanca);
ID2 = ifft2(FT_ESM2);
figure, imagesc(abs(ID2)), colormap gray; title('Resultado Desencriptación Falsa'); axis off;
