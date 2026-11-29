# My Hype

Portal de tendências e cultura para quem acompanha música, games, cinema, moda, tecnologia e creators.

🌐 **Site:** [https://my-hype.vercel.app/](https://my-hype.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/MyHype](https://github.com/JorgeRamalho/MyHype)

## Sobre

O My Hype reúne, em uma única página, curadoria de assuntos em alta, vitrine de parcerias e matrícula da comunidade. O visitante escolhe uma categoria, vê os destaques e os trabalhos dos parceiros, e se cadastra sem sair do portal. A identidade visual usa o globo da marca e um fundo de céu estrelado.

## Funcionalidades

- Carrossel de projetos e parcerias, com avanço automático e link para o site de cada parceiro; a campanha interna leva à matrícula.
- Abertura com o slogan, chamada para matrícula e globo que rola a página até o portfólio.
- Seis categorias: Música, Games, Cinema & Séries, Moda & Street, Tecnologia e Creators.
- Grade de destaques com título, texto, autor e tempo de leitura.
- Portfólio em grupos: Design Inovador, Case de Sucesso, Office Business, Hi-Tech e Mobilidade & Lifestyle.
- Matrícula com máscara e validação de CPF, telefone, CEP e e-mail, medidor de força da senha e número no formato `MH-ANO-XXXXXX`.
- Entrada com e-mail e senha, nome no cabeçalho e cadastro guardado no navegador.
- Fundo de estrelas em parallax e botão para voltar ao topo.

## Tecnologias

- HTML5, CSS3 e JavaScript
- React 18 e TypeScript
- Vite

## Como executar

Com o Node.js e o npm instalados:

```bash
git clone https://github.com/JorgeRamalho/MyHype.git
cd MyHype
npm install
npm run dev
```

O portal abre em `http://localhost:5173`.

Para ver a versão de produção na máquina local:

```bash
npm run build
npm run preview
```

A pré-visualização abre em `http://localhost:4173`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `html5/` | Página de entrada (`index.html`) e demonstração do fundo estrelado |
| `css3/` | Folha de estilo do portal |
| `typescript/` | Componentes React, dados e tipos |
| `javascript/` | Máscaras e validações |
| `assets/` | Imagens, logomarca e favicons |
| `vite.config.ts` | Servidor de desenvolvimento (porta 5173) e build |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
