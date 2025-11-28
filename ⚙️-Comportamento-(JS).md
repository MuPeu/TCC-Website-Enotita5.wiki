<p>O arquivo <strong>script.js</strong> concentra todas as funcionalidades dinâmicas do site da Enótita 5. Ele foi estruturado para melhorar a experiência do usuário, oferecendo interações intuitivas sem comprometer o desempenho do site. Atualmente, o JavaScript controla três comportamentos principais: redimensionamento automático da textarea, funcionamento do carrossel e abertura do menu hambúrguer.</p>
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
<h2>✏️ Redimensionamento Automático da Textarea</h2>
<p>Essa funcionalidade detecta a quantidade de texto inserida na <code>&lt;textarea&gt;</code> e ajusta sua altura automaticamente, evitando barras de rolagem internas e mantendo o layout limpo.</p>
<ul>
  <li>Expande dinamicamente conforme o texto aumenta.</li>
  <li>Calcula a altura com base na altura de linha.</li>
  <li>Mantém uma altura mínima para não deformar o design.</li>
</ul>
<p>Esse comportamento melhora a usabilidade em campos de mensagem, evitando que o usuário precise aumentar manualmente o campo.</p>
<hr>
<h2>🎞️ Carrossel (Slides)</h2>
<p>O carrossel é uma das interações mais importantes do site. Ele permite navegação fluida entre slides e muda automaticamente após um intervalo de tempo.</p>
<ul>
  <li><strong>Identifica</strong> automaticamente os slides dentro da classe <code>.carousel-track</code>.</li>
  <li><strong>Centraliza</strong> o slide atual e organiza o anterior e o próximo utilizando classes (<code>prev</code>, <code>center</code>, <code>next</code>).</li>
  <li><strong>Autoplay</strong> com rotação automática a cada 4 segundos.</li>
  <li><strong>Pausas temporárias</strong> quando o usuário interage manualmente (navega nos botões).</li>
  <li><strong>Navegação manual</strong> através dos botões “Prev” e “Next”.</li>
</ul>
<p>O script isola o carrossel em uma função autoexecutável (IIFE), garantindo que não interfira em outros elementos do site.</p>
<hr>
<h2>🍔 Menu Hambúrguer (Mobile)</h2>
<p>O menu mobile utiliza um botão tipo “hambúrguer” que ativa ou desativa a navegação em telas menores. O JavaScript adiciona e remove classes para controlar o estado visual.</p>
<ul>
  <li>Alterna a classe <code>active</code> no ícone do hambúrguer.</li>
  <li>Exibe ou oculta o menu de navegação.</li>
  <li>Torna o site totalmente funcional em dispositivos móveis.</li>
</ul>
<p>Essa funcionalidade garante acessibilidade e adaptação do layout em diferentes resoluções.</p>
<hr>
<h2>⚡ Resumo das Funcionalidades</h2>
<ul>
  <li><strong>Redimensionamento da textarea</strong> — melhora a experiência de escrita.</li>
  <li><strong>Carrossel automático e interativo</strong> — destaque visual dinamizado.</li>
  <li><strong>Menu responsivo com hambúrguer</strong> — navegação amigável no mobile.</li>
</ul>
<p>O <strong>script.js</strong> foi escrito com foco em simplicidade, eficiência e clareza, utilizando apenas JavaScript puro para garantir compatibilidade máxima.</p>