<div align="center">

<img src="midia/abertura.svg" alt="Barbara Valentina. Convite digital de 15 anos, por Sara Torelli Vaz" width="100%">

<br>

![HTML5](https://img.shields.io/badge/HTML5-10305f?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-10305f?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-10305f?style=for-the-badge&logo=javascript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js_22-10305f?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres_·_Neon-10305f?style=for-the-badge&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-10305f?style=for-the-badge&logo=vercel&logoColor=white)

</div>

<table>
<tr>
<td width="38%" align="center">
<img src="midia/convite-abrindo.webp" alt="Animação do convite: o envelope se abre, o cartão aparece e as seções passam uma a uma" width="300">
</td>
<td>

### Um convite que se abre na mão

Quem recebe toca no lacre de prata, o envelope se abre e o cartão sobe com o nome da aniversariante. Dali em diante a pessoa rola por uma noite azul de lírios e brilhos, vê a contagem regressiva, confirma a presença do grupo todo e encontra as sugestões de presente.

Do outro lado, a família acompanha as respostas em um painel com senha.

**O que o projeto tem**

- Envelope animado com lacre, aba e cartão
- Glitter e lírios em movimento
- Contagem regressiva pelo relógio do servidor
- Confirmação de presença para várias pessoas
- Rotas para Google Maps e Waze
- Painel privado com totais, nomes e exclusão
- Troca de senha feita pela própria família

</td>
</tr>
</table>

<img src="midia/divisor.svg" alt="" width="100%">

## Telas

<table>
<tr>
<td><img src="midia/1-envelope-e-abertura.webp" alt="Envelope fechado e abertura do convite"></td>
<td><img src="midia/2-contagem-e-traje.webp" alt="Contagem regressiva e traje"></td>
</tr>
<tr>
<td><img src="midia/3-confirmacao-de-presenca.webp" alt="Formulário de presença e revisão antes do envio"></td>
<td><img src="midia/4-presentes-e-despedida.webp" alt="Sugestões de presente e agradecimento"></td>
</tr>
</table>

<div align="center"><img src="midia/5-painel-da-familia.webp" alt="Painel da família com nomes de exemplo" width="60%"></div>

<img src="midia/divisor.svg" alt="" width="100%">

## Especificações técnicas

| Parte | Como foi feita |
| --- | --- |
| **Interface** | HTML, CSS e JavaScript puros, sem framework e sem etapa de build |
| **Animações** | `@keyframes` em CSS para envelope, flores e textos; `canvas` para o glitter |
| **Desempenho** | Imagens WebP em vários tamanhos, carregamento sob demanda e `IntersectionObserver` |
| **Servidor** | Funções Node.js 22 na Vercel, na região de São Paulo |
| **Banco** | Postgres no Neon, com consultas parametrizadas |
| **Testes** | 11 testes de servidor com `node:test` e testes de tela com Playwright |
| **Navegadores** | Testado em Chrome, Edge, Firefox e WebKit, o motor do Safari |

### Como as peças se conectam

```mermaid
flowchart LR
    A([Pessoa convidada]) --> B[Convite]
    B -->|confirma presença| C[API Node.js]
    C -->|valida e grava| D[(Postgres)]
    E([Família]) -->|entra com senha| F[Painel]
    F --> C
```

<details>
<summary><b>Segurança e privacidade</b></summary>
<br>

- As respostas não têm leitura pública. Só aparecem no painel, depois da senha.
- A senha é guardada como resumo `scrypt` com sal, nunca em texto.
- A sessão usa cookie `HttpOnly`, `Secure` e `SameSite=Strict`, e expira em 12 horas.
- Trocar a senha desconecta todos os aparelhos.
- Há limite de tentativas de senha e de envios por endereço.
- `Content-Security-Policy` libera apenas os scripts da própria página.
- O formulário pede só nome, sobrenome, presença e a idade das crianças.

</details>

<details>
<summary><b>Confirmação de presença sem duplicar</b></summary>
<br>

Cada envio leva uma chave única. Se a internet cair e a pessoa tentar de novo, o servidor reconhece a mesma resposta e não grava duas vezes. O grupo inteiro entra de uma vez ou não entra, e a mensagem de sucesso só aparece depois da gravação no banco.

</details>

<details>
<summary><b>Acessibilidade</b></summary>
<br>

- Quem prefere menos movimento no aparelho recebe a abertura sem animação.
- Campos com rótulo, mensagens de erro ao lado e avisos para leitores de tela.
- Elementos decorativos ficam fora da leitura.

</details>

<img src="midia/divisor.svg" alt="" width="100%">

> Este repositório é a apresentação do projeto. O código e o endereço do convite são privados, e as telas usam data, local e nomes de exemplo para proteger a família.

<div align="center">
<br>
<img src="midia/assinatura.svg" alt="Design e desenvolvimento: Sara Torelli Vaz" width="100%">
<br><br>

[![GitHub](https://img.shields.io/badge/GitHub-SaraTorelli-10305f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SaraTorelli)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-Sara_Torelli-5b8fe0?style=for-the-badge)](https://portifolio-sara-six.vercel.app)

</div>
