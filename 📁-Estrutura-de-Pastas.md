<p>Esta seção documenta toda a organização interna do projeto da Enótita 5. A estrutura foi planejada para permitir fácil manutenção, leitura clara e expansão futura. Cada diretório cumpre um papel específico dentro do desenvolvimento do site.</p>
<hr>
<nav>
<ul>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki">Home da Wiki</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%93%81-Estrutura-de-Pastas">Estrutura de Pastas</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%8F%A2-Sobre-o-Projeto">Sobre o Projeto</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%A7%A9-Tecnologias-Utilizadas">Tecnologias Utilizadas</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%8E%A8-Design-e-Estilos-(CSS)">Design e Estilos (CSS)</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%E2%9A%99%EF%B8%8F-Comportamento-(JS)">Comportamento (JS)</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%9A%80-Publica%C3%A7%C3%A3o-(Deploy)">Publicação / Deploy</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%F0%9F%93%9D-Changelog">Changelog</a></li>
        <li><a href="https://github.com/MuPeu/TCC-Website-Enotita5/wiki/%E2%9C%A8-Cr%C3%A9ditos">Créditos</a></li>
      </ul>
</nav>
<hr>
<h2>📌 Visão Geral</h2>
<p>A estrutura principal do repositório consiste nos seguintes elementos:</p>
<pre>
TCC-Website-Enotita5/
│
├── index.html
├── src/
│   ├── styles/
│   │   ├── global.css
│   │   └── style.css
│   └── scripts/
│       └── script.js
│
└── assets/
    ├── imgs/
    └── fonts/
        └── FiraCode/
</pre>
<hr>
<h2>📄 index.html</h2>
<p>Arquivo central do projeto, responsável por estruturar a página inicial e organizar o conteúdo principal. Contém toda a base semântica do site e os links para os arquivos CSS e JavaScript.</p>
<hr>
<h2>📂 /src/styles</h2>
<p>Diretório que engloba as folhas de estilo separadas por função:</p>
<ul>
  <li><strong>global.css</strong> — Configurações globais, reset e padronização visual.</li>
  <li><strong>style.css</strong> — Estilos específicos da página e dos elementos principais do site.</li>
</ul>
<hr>
<h2>📂 /src/scripts</h2>
<p>Diretório destinado aos scripts JavaScript do projeto.</p>
<ul>
  <li><strong>script.js</strong> — Responsável por comportamentos dinâmicos do site, incluindo eventuais interações, ajustes visuais e funcionalidades futuras.</li>
</ul>
<hr>
<h2>🖼️ /assets</h2>
<p>Diretório responsável por armazenar todos os recursos estáticos do projeto:</p>
<ul>
  <li><strong>imgs/</strong> — Imagens utilizadas no site, incluindo banners e elementos gráficos.</li>
  <li><strong>fonts/FiraCode/</strong> — Conjunto da fonte Fira Code usada no projeto.</li>
</ul>
<p>A separação organizada de imagens e fontes facilita manutenção, reutilização e substituição dos recursos.</p>