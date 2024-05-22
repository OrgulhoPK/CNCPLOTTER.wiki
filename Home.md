# Passos para Criação de uma CNC-Plotter


Esta máquina CNC é alimentada por dois motores de passo e um motor servo. Ou seja, ela atua ao longo dos eixos X, Y e Z. Além disso, todos esses motores são ativados usando o driver de motor L293D e a placa Arduino UNO. Se quisermos desenhar um caractere com esta máquina CNC, é necessário obter seu código G. O software Inkscape foi usado para isso. 
Além disso, o programa Arduino configura a máquina CNC para funcionar, e um programa de processamento é usado para executar o código G. Neste tutorial, descrevemos passo a passo como fazer tudo isso, e ao final do tutorial, você poderá criar facilmente uma máquina CNC em casa.

***
## Lista de Materiais Necessários

### Materiais de Construção

**Arduino UNO**
   - **Descrição:** Controlador principal para receber e processar os comandos do arquivo G-code.
   - **Quantidade:** 1 unidade

**Placa driver de motor L293D (Motor Shield)**
   - **Descrição:** Permite o controle dos motores de passo, para mover os eixos X e Y.
   - **Quantidade:** 1 unidade

**Gravador CD/DVD**
   - **Descrição:**
   - **Quantidade:** 2 unidades

**Servo motor**
   - **Descrição:**
   - **Quantidade:** 1 unidade

**Fio de Cobre**
   - **Tipo:** Flexível, 0.75mm
   - **Quantidade:** 2 metros

**Parafusos**
   - **Tipo:** M4x35mm
   - **Quantidade:** 10 unidades

**Porcas para parafuso**
   - **Tipo:** M4x35mm
   - **Quantidade:** 40 unidades

**Ruelas para parafuso**
   - **Tipo:** M4x35mm
   - **Quantidade:** 40 unidades

**Caneta**
   - **Tipo:** Comum, esferográfica
   - **Quantidade:** 1 unidades

**Mola**
   - **Tipo:** Sirva no parafuso M4x35mm
   - **Quantidade:** 20 unidades

**Mola**
   - **Tipo:** Sirva no parafuso M4x35mm
   - **Quantidade:** 20 unidades

**Placa Metálica 5x5cm**
   - **Quantidade:** 1

**Placa de Espuma ou Metálica 10x5cm**
   - **Quantidade:** 1

Todos os softwares e códigos estão disponíveis no repósitório desse github.

***