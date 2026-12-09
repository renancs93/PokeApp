# PokeApp

Aplicativo Pokédex em Xamarin.Forms que consome a PokéAPI para listar, buscar e detalhar Pokémon.

## Funcionalidades

- Lista inicial de Pokémon carregada da PokéAPI
- Busca de Pokémon pelo nome
- Tela de detalhes com imagem, nome, peso, altura e tipos
- Tela de informações com habitat, experiência base, habilidades, itens e imagens do Pokémon

## Stack

- C# com Xamarin.Forms e Xamarin.Essentials (projeto compartilhado em .NET Standard 2.0)
- PokéAPI, consumida com a biblioteca PokeApiNet
- Newtonsoft.Json

## Telas

<img src="https://github.com/renancs93/PokeApp/blob/master/prints-app/Screenshot_1.png">
<img src="https://github.com/renancs93/PokeApp/blob/master/prints-app/Screenshot_2.png">
<img src="https://github.com/renancs93/PokeApp/blob/master/prints-app/Screenshot_3.png">

## Pré-requisitos

- Visual Studio com o workload de desenvolvimento mobile com .NET (Xamarin)
- Emulador ou aparelho Android, ou ambiente iOS, para executar o aplicativo
- Conexão com a internet, para consultar a PokéAPI

## Como rodar

1. Abra a solução `PokeApp.sln` no Visual Studio.
2. Restaure os pacotes NuGet da solução.
3. Selecione o projeto de inicialização da plataforma desejada (`PokeApp.Android` ou `PokeApp.iOS`) e execute em um emulador ou aparelho.

## Estrutura

- `PokeApp.sln` — solução do aplicativo
- `PokeApp/PokeApp` — projeto compartilhado Xamarin.Forms (telas `MainPage`, `DetailPage` e `InformationPage`, modelo em `Model` e serviço em `Service`)
- `PokeApp/PokeApp.Android` — projeto Android
- `PokeApp/PokeApp.iOS` — projeto iOS
- `prints-app` — screenshots do aplicativo
