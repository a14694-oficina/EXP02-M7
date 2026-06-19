Este projeto é uma aplicação web desenvolvida para gerir informações sobre clubes e jogadores de futebol. A aplicação permite visualizar, adicionar, editar e apagar dados de jogadores, bem como filtrar jogadores por país e clube.

## Funcionalidades

- **Visualização de Clubes:** Exibe uma lista de clubes de futebol com detalhes como nome, país, idade e estádio.
- **Visualização de Jogadores:** Apresenta uma lista de jogadores de futebol, incluindo nome, país, idade, posição e clube.
- **Adicionar Jogador:** Permite adicionar novos jogadores à base de dados.
- **Editar Jogador:** Funcionalidade para editar os detalhes de um jogador existente através de um modal.
- **Apagar Jogador:** Opção para remover jogadores da base de dados.
- **Filtragem:** Filtra jogadores por país e por clube para facilitar a pesquisa.

## Tecnologias Utilizadas

- **Frontend:**
  - **HTML5:** Estrutura da página web.
  - **CSS3:** Estilização e layout responsivo.
  - **JavaScript:** Lógica de interação e manipulação do DOM.
- **Backend/Base de Dados:**
  - **Supabase:** Utilizado como backend-as-a-service para gestão da base de dados (clubes e jogadores) e operações CRUD (Create, Read, Update, Delete).

## Estrutura do Projeto

- `index.html`: Ficheiro principal que contém a estrutura HTML da aplicação.
- `style.css`: Ficheiro de estilos CSS para a aparência da aplicação.
- `script.js`: Ficheiro JavaScript que implementa a lógica da aplicação, incluindo a interação com o Supabase.

## Como Executar o Projeto (Localmente)

1.  **Configurar o Supabase:**
    - Crie um novo projeto no [Supabase](https://supabase.io/).
    - Configure as tabelas `clube` e `jogador` com as colunas apropriadas (conforme inferido pelo `script.js`).
    - Obtenha as suas credenciais de `API URL` e `Anon Key` do Supabase.

2.  **Atualizar Credenciais:**
    - No ficheiro `script.js`, substitua os placeholders `YOUR_SUPABASE_URL` e `YOUR_SUPABASE_ANON_KEY` pelas suas credenciais do Supabase:
    ```javascript
    const supabaseClient = supabase.createClient(
      'YOUR_SUPABASE_URL',
      'YOUR_SUPABASE_ANON_KEY'
    );
    ```

3.  **Abrir no Navegador:**
    - Abra o ficheiro `index.html` diretamente no seu navegador web preferido.
