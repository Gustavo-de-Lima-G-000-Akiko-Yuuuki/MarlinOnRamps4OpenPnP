# MarlinOnRamps4OpenPnP

Este repositório visa fornecer uma configuração otimizada do firmware Marlin para uso com placas RAMPS, especificamente adaptado para o projeto OpenPnP. O objetivo é facilitar a integração de máquinas CNC baseadas em Marlin (como impressoras 3D convertidas) em sistemas de pick-and-place OpenPnP.

## Visão Geral do Projeto

O Marlin é um firmware de código aberto amplamente utilizado em impressoras 3D. Este projeto adapta o Marlin para controlar os eixos de uma máquina pick-and-place, utilizando a popular placa controladora RAMPS (RepRap Arduino Mega Pololu Shield). A integração com o OpenPnP permite o controle preciso dos movimentos da máquina para montagem de componentes eletrônicos.

## Funcionalidades

*   **Controle de Eixos:** Movimentação precisa dos eixos X, Y e Z.
*   **Comandos G-code:** Suporte para comandos G-code padrão, compatíveis com o OpenPnP.
*   **Configuração Otimizada:** Parâmetros de firmware ajustados para operações de pick-and-place, incluindo velocidades, acelerações e limites de movimento.
*   **Compatibilidade:** Projetado para funcionar com placas RAMPS 1.4 e Arduino Mega 2560.

## Pré-requisitos

*   Placa Arduino Mega 2560
*   RAMPS 1.4 Shield
*   Drivers de motor de passo (A4988, DRV8825, etc.)
*   Motores de passo NEMA 17
*   Software Arduino IDE
*   OpenPnP (instalado e configurado em seu sistema)

## Instalação e Configuração

1.  **Clone o Repositório:**
    ```bash
    git clone https://github.com/Gustavo-de-Lima-G-000-Akiko-Yuuuki/MarlinOnRamps4OpenPnP.git
    ```
2.  **Abra no Arduino IDE:** Abra o projeto Marlin no Arduino IDE.
3.  **Ajuste as Configurações:** Revise e ajuste as configurações no `Configuration.h` e `Configuration_adv.h` para corresponder à sua máquina (tamanho da área de trabalho, passos por mm, etc.).
4.  **Compile e Carregue:** Compile o firmware e carregue-o para o seu Arduino Mega.
5.  **Configuração no OpenPnP:** Configure o OpenPnP para se comunicar com a placa RAMPS, utilizando as configurações de porta serial e baud rate apropriadas.

## Contribuições

Contribuições são bem-vindas! Se você tiver melhorias, correções de bugs ou novas funcionalidades, sinta-se à vontade para abrir uma issue ou enviar um pull request.

## Licença

Este projeto é licenciado sob a licença MIT. Consulte o arquivo `LICENSE` para obter detalhes.

