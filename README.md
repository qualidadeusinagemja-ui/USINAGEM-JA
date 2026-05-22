<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Usinagem J.A. | Qualidade e Precisão em Serviço de Usinagem</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: Arial, Helvetica, sans-serif; color: #222; background: #f7f7f7; line-height: 1.6; }
    header { background: #111; color: white; padding: 18px 7%; position: sticky; top: 0; z-index: 10; display: flex; justify-content: space-between; align-items: center; }
    header h1 { font-size: 24px; color: #fff; }
    header span { color: #c60000; }
    nav a { color: white; text-decoration: none; margin-left: 18px; font-weight: bold; font-size: 14px; }
    nav a:hover { color: #e00000; }
    .hero { min-height: 82vh; background: linear-gradient(rgba(0,0,0,.68), rgba(0,0,0,.55)), url('https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=1600&q=80') center/cover; color: white; display: flex; align-items: center; padding: 7%; }
    .hero-content { max-width: 760px; }
    .hero h2 { font-size: clamp(38px, 7vw, 72px); line-height: 1.05; margin-bottom: 18px; }
    .hero p { font-size: 20px; margin-bottom: 28px; }
    .btn { display: inline-block; background: #c60000; color: white; padding: 14px 24px; border-radius: 8px; text-decoration: none; font-weight: bold; margin-right: 12px; }
    .btn.secondary { background: white; color: #111; }
    section { padding: 70px 7%; background: white; }
    section:nth-child(even) { background: #f2f2f2; }
    .section-title { color: #c60000; font-size: 34px; margin-bottom: 22px; text-transform: uppercase; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 22px; }
    .card { background: white; border-radius: 14px; padding: 26px; box-shadow: 0 8px 24px rgba(0,0,0,.08); border-top: 5px solid #c60000; }
    .card h3 { margin-bottom: 10px; color: #111; }
    .dark { background: #151515; color: white; }
    .dark .section-title { color: white; }
    .dark .card { background: #222; color: white; }
    ul { margin-left: 20px; }
    .equip-list li { margin-bottom: 8px; }
    .quality-box { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 22px; align-items: stretch; }
    .contact { background: #c60000; color: white; text-align: center; }
    .contact .section-title { color: white; }
    footer { background: #111; color: white; text-align: center; padding: 24px 7%; }
    @media (max-width: 760px) { header { flex-direction: column; gap: 10px; } nav a { margin: 0 8px; display: inline-block; } .hero { min-height: 70vh; } }
  </style>
</head>
<body>
  <header>
    <h1>USINAGEM <span>J.A.</span></h1>
    <nav>
      <a href="#inicio">Início</a>
      <a href="#sobre">Sobre</a>
      <a href="#servicos">Serviços</a>
      <a href="#estrutura">Estrutura</a>
      <a href="#qualidade">Qualidade</a>
      <a href="#contato">Contato</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="hero-content">
        <h2>Qualidade e precisão em serviço de usinagem</h2>
        <p>Desde 1992, oferecendo soluções em usinagem com tecnologia, eficiência e compromisso com o cliente.</p>
        <a class="btn" href="#contato">Solicitar orçamento</a>
        <a class="btn secondary" href="#servicos">Conheça nossos serviços</a>
      </div>
    </section>

    <section id="sobre">
      <h2 class="section-title">Sobre a Usinagem J.A.</h2>
      <p>A Usinagem J.A. foi fundada pelo Sr. José Santos da Silva, conhecido carinhosamente como Sr. Gastão. Com experiência desde jovem como torneiro mecânico, ele iniciou a empresa em 1992, transformando o quintal de sua residência em um pequeno galpão.</p>
      <p>Com esforço, dedicação e amor pela usinagem, ensinou seus filhos a arte da profissão. Hoje, seus filhos continuam à frente da empresa, mantendo vivo o legado de qualidade, responsabilidade e crescimento.</p>
    </section>

    <section>
      <div class="grid">
        <div class="card">
          <h3>Missão</h3>
          <p>Fornecer soluções de usinagem de alta precisão e qualidade, superando as expectativas dos clientes com eficiência, pontualidade e respeito aos envolvidos.</p>
        </div>
        <div class="card">
          <h3>Visão</h3>
          <p>Ser reconhecida em Minas Gerais e em todo o território nacional como referência no setor de usinagem, destacando-se em tecnologia e inovação.</p>
        </div>
        <div class="card">
          <h3>Valores</h3>
          <p>Qualidade, inovação, satisfação do cliente, ética, integridade e segurança.</p>
        </div>
      </div>
    </section>

    <section id="servicos" class="dark">
      <h2 class="section-title">Principais Serviços</h2>
      <div class="grid">
        <div class="card"><h3>Usinagem</h3><p>Execução de peças industriais com precisão, controle e qualidade.</p></div>
        <div class="card"><h3>Fresagem</h3><p>Processos de fresagem para diferentes geometrias e necessidades industriais.</p></div>
        <div class="card"><h3>Torneamento</h3><p>Serviços de torneamento CNC e convencional conforme especificações técnicas.</p></div>
        <div class="card"><h3>Furação</h3><p>Furação, rosqueamento e operações complementares para peças industriais.</p></div>
      </div>
    </section>

    <section id="estrutura">
      <h2 class="section-title">Estrutura e Equipamentos</h2>
      <p>A Usinagem J.A. investe continuamente em equipamentos de tecnologia para garantir agilidade e precisão aos clientes.</p>
      <br />
      <div class="grid">
        <div class="card"><h3>Torno Vertical</h3><p>Com ferramenta acionada, comando Fanuc, placa hidráulica de 24”, torre de 12 posições e capacidade para peças de grande porte.</p></div>
        <div class="card"><h3>Centro de Usinagem Horizontal</h3><p>Equipamento com 4 eixos e duplo pallet, ideal para usinagem com alta produtividade.</p></div>
        <div class="card"><h3>Tridimensional CNC</h3><p>Área de medição x 1.013 mm, y 2.013 mm, z 810 mm, com capacidade sobre a mesa de até 5.000 kg.</p></div>
        <div class="card"><h3>Centros de Usinagem Verticais</h3><p>Hartford LG-1370, Dahlih 500, Travis M1500 e Travis M2000.</p></div>
        <div class="card"><h3>Tornos</h3><p>Torno horizontal Nardini Logic 195 e tornos convencionais Nardini NDT 650 e NDT 350.</p></div>
        <div class="card"><h3>Equipamentos de Apoio</h3><p>Rosqueadeiras elétricas, solda MIG, corte plasma CNC e empilhadeira Yale com capacidade de 2.500 kg.</p></div>
      </div>
    </section>

    <section id="qualidade" class="dark">
      <h2 class="section-title">Qualidade</h2>
      <div class="quality-box">
        <div class="card">
          <h3>ISO 9001:2015</h3>
          <p>Empresa certificada na ABNT NBR ISO 9001:2015, com validade até 22/04/2027.</p>
        </div>
        <div class="card">
          <h3>Política da Qualidade</h3>
          <p>Buscar a satisfação do cliente J.A., com qualidade, no melhor tempo possível, promovendo a melhoria contínua dos processos e atendendo aos requisitos legais aplicáveis.</p>
        </div>
      </div>
    </section>

    <section>
      <h2 class="section-title">Clientes e Parcerias</h2>
      <p>A Usinagem J.A. valoriza cada parceria e se compromete em entregar soluções personalizadas para cada projeto, sempre com qualidade e eficiência.</p>
      <br />
      <div class="grid">
        <div class="card"><h3>Sideral</h3><p>Fundição e Siderurgia.</p></div>
        <div class="card"><h3>PAM Saint-Gobain</h3><p>Cliente parceiro em soluções industriais.</p></div>
      </div>
    </section>

    <section id="contato" class="contact">
      <h2 class="section-title">Entre em contato</h2>
      <p><strong>E-mail:</strong> comercialusinagemja@gmail.com</p>
      <p><strong>Telefone/WhatsApp:</strong> +55 (37) 3242-1882</p>
      <p><strong>Endereço:</strong> Rua Armando Rodrigues Oliveira, 69, Bairro Eldorado, Itaúna/MG - CEP 35680-752</p>
      <br />
      <a class="btn secondary" href="mailto:comercialusinagemja@gmail.com">Enviar e-mail</a>
      <a class="btn secondary" href="tel:+553732421882">Ligar agora</a>
    </section>
  </main>

  <footer>
    <p>USINAGEM J.A. — Qualidade e precisão em serviço de usinagem</p>
    <p>© 2026 Todos os direitos reservados.</p>
  </footer>
</body>
</html>
