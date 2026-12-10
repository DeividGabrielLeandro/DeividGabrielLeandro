<p align="center">
  <img src="banner (1).svg" alt="Deivid Gabriel Leandro · Desenvolvedor em formação · C# · .NET · Hyerofania" width="100%">
</p>

<p align="center">
  <i>Construo aplicações reais para aprender de verdade: banco de dados, interface, APIs e organização de projeto.</i><br>
  Criador da <b>Hyerofania</b>, onde cada projeto leva o nome de um deus do Olimpo.
</p>

<p align="center">
  <img src="folhas-caindo.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Sobre mim <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  Estudante de <b>Programação de Jogos Digitais</b> no <b>SENAI</b>.<br>
  Aprendo construindo: transformo o que estudo em aplicações reais, com banco de dados, versionamento e organização de projeto.<br>
  Agora estou desenvolvendo o <b>Hermes</b>, um site full-stack com API em <b>ASP.NET Core</b>, <b>PostgreSQL</b> e <b>JavaScript</b> que conversa com várias IAs.<br>
  Já desenvolvi um app mobile completo com <b>.NET MAUI</b> e <b>SQLite</b>.<br>
  Tenho interesse em <b>desenvolvimento de software</b>, <b>cibersegurança</b> e projetos que unem <b>software e hardware</b>.
</p>

<p align="center">
  <img src="folhas-caindo-coroa.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Hyerofania <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  <i>Hierofania: a manifestação do sagrado. Do grego</i> hierós <i>(sagrado) +</i> phaínein <i>(mostrar).</i>
</p>

<p align="center">
  <b>Mitologia em forma de código.</b><br>
  A Hyerofania é a marca dos meus projetos. Cada um recebe o nome de um deus da mitologia grega, de acordo com o que ele faz.
</p>

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="icone_B_estatua.png" alt="Ícone do ATHENA" width="80"><br>
      <b>ATHENA</b><br>
      <sub><i>deusa da sabedoria</i></sub><br><br>
      App que organiza os estudos<br><br>
      <sub>✓ concluído</sub>
    </td>
    <td align="center" width="25%">
      <img src="icone-hermes.png" alt="Ícone do Hermes" width="80"><br>
      <b>HERMES</b><br>
      <sub><i>mensageiro dos deuses</i></sub><br><br>
      Site que leva as suas mensagens até as IAs<br><br>
      <sub>v2.5 no ar</sub>
    </td>
    <td align="center" width="25%">
      <img src="coroa.svg" alt="Coroa de louros" width="80"><br>
      <b>OLIMPO</b><br>
      <sub><i>morada dos deuses</i></sub><br><br>
      Login único para todos os sites da Hyerofania<br><br>
      <sub>em breve</sub>
    </td>
    <td align="center" width="25%">
      <img src="coroa.svg" alt="Coroa de louros" width="80"><br>
      <b>HEFESTO</b><br>
      <sub><i>ferreiro dos deuses</i></sub><br><br>
      Uma forja onde várias IAs trabalham em equipe<br><br>
      <sub>em breve</sub>
    </td>
  </tr>
</table>
</div>

<p align="center">
  <img src="folhas-caindo.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Projetos em destaque <img src="ramo-dir.svg" alt="" height="22"></h2>

### HERMES · Site de chat com IA *(em desenvolvimento)*

<img align="left" src="icone-hermes.png" alt="Ícone do Hermes" width="96">

Site full-stack para conversar com várias IAs num só lugar, cada pessoa com as próprias chaves de API. A **v2.5 está no ar**: cinco provedores (NVIDIA, Groq, Gemini, OpenRouter e OpenAI) reconhecidos pela chave, **memória em camadas** com resumos automáticos, troca de provedor quando um falha, login por token JWT e chaves, mensagens e títulos criptografados no banco. O próximo passo é o **modo conselho**: várias IAs respondendo a mesma pergunta e uma juntando o melhor de cada resposta.

<br clear="left">

<details>
<summary><b>Como o Hermes funciona por dentro</b></summary>
<br>

1. O site manda a mensagem para a API com o token JWT, e a API descobre quem é a pessoa pelo e-mail que está dentro dele.
2. A API confere se a conversa é dessa pessoa e descobre qual provedor e qual modelo a conversa usa.
3. Pega a chave do usuário daquele provedor e a descriptografa (AES-256-GCM).
4. Monta o contexto: a instrução de sistema, a memória (os resumos da conversa, da pasta do provedor e geral) e as últimas mensagens.
5. Envia tudo para o provedor. Como todos usam o formato da OpenAI, um único método atende os cinco.
6. Salva a resposta criptografada e devolve para o site.
7. Quando a conversa acumula mensagens novas, uma IA atualiza o resumo. Ela é escolhida por uma lista de prioridade, e, se uma falhar, a próxima assume.

</details>

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![AES-256-GCM](https://img.shields.io/badge/AES--256--GCM-5A5A5A?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![5 provedores de IA](https://img.shields.io/badge/5_provedores_de_IA-730C1E?style=flat-square)

→ [**Ver o projeto**](https://github.com/DeividGabrielLeandro/Hermes) · [**Abrir o site**](https://hermes-b1r.pages.dev)

### ATHENA · Aplicativo

<img align="left" src="icone_B_estatua.png" alt="Ícone do ATHENA" width="96">

Aplicativo Android para organizar os estudos: cronômetro, metas, sessões com a anotação do que foi estudado e uma assistente com IA. Começou como uma [versão de terminal](https://github.com/DeividGabrielLeandro/Sistema-de-Estudo-CSharp) em C# e SQL Server, e virou o aplicativo que eu uso todo dia para contar o meu tempo de estudo.

<br clear="left">

![.NET MAUI](https://img.shields.io/badge/.NET_MAUI-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![XAML](https://img.shields.io/badge/XAML-0C54C2?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

→ [**Ver o projeto**](https://github.com/DeividGabrielLeandro/ATHENA-Aplicativo)

### Comunicação óptica com laser

Transforma uma mensagem em binário, envia pelo feixe de um laser controlado por um Arduino e reconstrói o texto no computador com um ESP32 e um sensor de luz.

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)

→ [**Ver o projeto**](https://github.com/DeividGabrielLeandro/Comunicacao-Via-Laser) · [**Ver a demonstração**](https://youtu.be/H8zstGOGnCA)

<p align="center">
  <img src="folhas-caindo-coroa.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Experiências <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  <b>Grand Prix SENAI de Inovação · Equipe CODEX</b><br>
  <sub>3º lugar na etapa regional</sub>
</p>

<p align="center">
  Desafio de inovação proposto pela <b>Piracanjuba</b>. Em equipe, desenvolvemos uma solução para um problema real da empresa, da ideia até a apresentação. Foi uma experiência de trabalho em equipe em uma iniciativa de tecnologia, com prazo e pressão de verdade.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/trabalho_em_equipe-730C1E?style=flat-square" alt="Trabalho em equipe">
  <img src="https://img.shields.io/badge/colabora%C3%A7%C3%A3o-730C1E?style=flat-square" alt="Colaboração">
  <img src="https://img.shields.io/badge/criatividade-730C1E?style=flat-square" alt="Criatividade">
  <img src="https://img.shields.io/badge/resolu%C3%A7%C3%A3o_de_problemas-730C1E?style=flat-square" alt="Resolução de problemas">
</p>

<p align="center">
  <img src="folhas-caindo.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Tecnologias <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center"><b>Linguagens e plataformas</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge" alt="C#">
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET">
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="ASP.NET Core">
  <img src="https://img.shields.io/badge/.NET_MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET MAUI">
  <img src="https://img.shields.io/badge/XAML-0C54C2?style=for-the-badge" alt="XAML">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
</p>

<p align="center"><b>Bancos de dados</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge" alt="SQL Server">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
</p>

<p align="center"><b>Segurança</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
  <img src="https://img.shields.io/badge/AES--256--GCM-5A5A5A?style=for-the-badge" alt="AES-256-GCM">
  <img src="https://img.shields.io/badge/BCrypt-5A5A5A?style=for-the-badge" alt="BCrypt">
</p>

<p align="center"><b>Ferramentas e hospedagem</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge" alt="Visual Studio">
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge" alt="VS Code">
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render">
  <img src="https://img.shields.io/badge/Cloudflare_Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Pages">
  <img src="https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logoColor=black" alt="Neon">
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini API">
</p>

<p align="center"><b>Aprendendo</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
</p>

<p align="center">
  <img src="folhas-caindo-coroa.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Estatísticas <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=DeividGabrielLeandro&show_icons=true&hide_border=false&bg_color=2A030C&title_color=D9B45A&icon_color=D9B45A&text_color=F6F0E4&border_color=5E0B20" alt="Estatísticas do GitHub" height="165">
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=DeividGabrielLeandro&layout=compact&hide_border=false&bg_color=2A030C&title_color=D9B45A&text_color=F6F0E4&border_color=5E0B20" alt="Linguagens mais usadas" height="165">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=DeividGabrielLeandro&background=2A030C&border=5E0B20&ring=D9B45A&fire=D9B45A&currStreakNum=F6F0E4&currStreakLabel=D9B45A&sideNums=F6F0E4&sideLabels=E9CF8A&dates=B9A47A&stroke=5E0B20" alt="Sequência de commits">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/DeividGabrielLeandro/deividgabrielleandro/output/cobra.svg" alt="Cobra comendo as contribuições" width="100%">
</p>

<p align="center">
  <img src="folhas-caindo.svg" alt="" width="100%">
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Objetivo <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  Estou construindo meu portfólio para entrar na área de tecnologia.<br>
  <b>Busco uma oportunidade de estágio remoto em desenvolvimento</b>, onde eu possa continuar evoluindo e transformar estudo em experiência profissional.
</p>

<h2 align="center"><img src="ramo-esq.svg" alt="" height="22"> Contato <img src="ramo-dir.svg" alt="" height="22"></h2>

<p align="center">
  <a href="mailto:deividgabrielleandro26@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://www.linkedin.com/in/deividgabrielleandro"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn"></a>
  <a href="https://youtube.com/@DeividGabrielLeandro"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

<p align="center">
  <img src="folhas-caindo-coroa.svg" alt="" width="100%">
</p>

<p align="center">
  <img src="rodape.svg" alt="Hyerofania · Mitologia em forma de código" width="100%">
</p>
