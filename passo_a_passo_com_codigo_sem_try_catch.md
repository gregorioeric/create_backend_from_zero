# Livraria Online
## Passo a Passo com Código — Backend Node.js + MySQL
*(Sem try/catch — Versão Simplificada para Comparação)*

> Esta versão utiliza **ES Modules**, **classes** e **async/await**, porém **sem try/catch** nos controllers. O objetivo é mostrar o fluxo principal do código de forma mais limpa, facilitando a compreensão antes de adicionar o tratamento de erros.

---

## Enunciado

Um cliente proprietário de uma livraria está contratando você para desenvolver um sistema backend de uma livraria online, para que ele possa cadastrar e vender livros pela internet. O sistema deverá permitir o gerenciamento de clientes, categorias de livros, editoras, livros e compras. Você deverá criar uma API REST utilizando Node.js com Express, conectada a um banco de dados MySQL, seguindo a estrutura de pastas e arquivos apresentada neste roteiro.

---

## Tabelas do Banco de Dados

- **clientes:** id_cliente (int), nome (varchar 100), email (varchar 100), telefone (varchar 20), data_cadastro (timestamp), cidade (varchar 100), estado (char 2)
- **categorias:** id_categoria (int), categoria (varchar 100)
- **editoras:** id_editora (int), nome (varchar 100), email (varchar 100), telefone (varchar 20), data_cadastro (timestamp)
- **livros:** id_livro (int), titulo (varchar 150), autor (varchar 100), ano_publicacao (year), preco (decimal 10,2), id_editora (int), id_categoria (int)
- **compras:** id_compra (int), qtde (int), valor (decimal 10,2), desconto (decimal 10,2), data_compra (timestamp), id_livro (int), id_cliente (int)

---

## Estrutura de Pastas do Projeto

```
livraria_loja_virtual/
  backend/
    .env
    server.js
    package.json
    src/
      database/
        database.js
      models/
        clienteModel.js
        categoriaModel.js
        editoraModel.js
        livroModel.js
        compraModel.js
      controllers/
        clienteController.js
        categoriaController.js
        editoraController.js
        livroController.js
        compraController.js
      routes/
        clienteRoutes.js
        categoriaRoutes.js
        editoraRoutes.js
        livroRoutes.js
        compraRoutes.js
      middlewares/
        clienteMiddleware.js
        categoriaMiddleware.js
        editoraMiddleware.js
        livroMiddleware.js
        compraMiddleware.js
      utils/
```

---

## Passo a Passo com Código

**1 -** Criar a pasta do projeto (ex: `livraria_loja_virtual`) pelo Explorador de Arquivos do Windows.

**2 -** Abrir a pasta no VSCode.

**3 -** Criar a pasta `backend` dentro da pasta do projeto.

**4 -** Criar o arquivo `server.js` dentro de `backend`.

**5 -** Abrir o terminal e navegar para a pasta `backend`:

```bash
cd backend
```

**6 -** Inicializar o projeto Node.js:

```bash
npm init -y
```

**7 -** Instalar as dependências do projeto:

```bash
npm install express bcrypt jsonwebtoken dotenv cors mysql2
```

**8 -** Instalar a dependência de desenvolvimento:

```bash
npm install -D nodemon
```

**9 -** Criar a pasta `src` dentro de `backend`.

**10 -** Criar as subpastas dentro de `src`: `models`, `controllers`, `routes`, `middlewares`, `database` e `utils`.

---

**11 -** Criar o arquivo `.env` na raiz de `backend` com as variáveis de ambiente:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=sua_senha_aqui
DB_NAME=livraria
JWT_SECRET=seu_jwt_secret_aqui
PORT=3000
```

---

**12 -** Abrir o `package.json` e atualizar a seção `"scripts"` e adicionar `"type": "module"`:

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

---

**13 -** Configurar o arquivo `server.js`:

**Arquivo: `backend/server.js`**
```javascript
import express from "express";
import cors from "cors";
import "dotenv/config";

import clienteRoutes   from "./src/routes/clienteRoutes.js";
import categoriaRoutes from "./src/routes/categoriaRoutes.js";
import editoraRoutes   from "./src/routes/editoraRoutes.js";
import livroRoutes     from "./src/routes/livroRoutes.js";
import compraRoutes    from "./src/routes/compraRoutes.js";

const app  = express();
const PORT = process.env.PORT || 3000;

app.use(cors());
app.use(express.json());

app.use("/clientes",   clienteRoutes);
app.use("/categorias", categoriaRoutes);
app.use("/editoras",   editoraRoutes);
app.use("/livros",     livroRoutes);
app.use("/compras",    compraRoutes);

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`);
});
```

---

**14 -** Criar o pool de conexões com o banco de dados em `src/database/database.js`:

**Arquivo: `src/database/database.js`**
```javascript
import mysql from "mysql2/promise";
import "dotenv/config";

const pool = mysql.createPool({
  host:     process.env.DB_HOST,
  user:     process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
});

export default pool;
```

---

**15 -** Criar os Models em `src/models/`:

**Arquivo: `src/models/clienteModel.js`**
```javascript
import pool from "../database/database.js";

class ClientesModel {
  async showClientes() {
    const [rows] = await pool.execute("SELECT * FROM clientes;");
    return rows;
  }

  async getClienteById(id) {
    const [rows] = await pool.execute(
      "SELECT * FROM clientes WHERE id_cliente = ?;",
      [id]
    );
    return rows;
  }

  async createCliente(clienteData) {
    const { nome, email, telefone, cidade, estado } = clienteData;
    const [row] = await pool.execute(
      "INSERT INTO clientes (nome, email, telefone, cidade, estado) VALUES (?, ?, ?, ?, ?);",
      [nome, email, telefone, cidade, estado]
    );
    return row;
  }

  async updateCliente(id, clienteData) {
    const { nome, email, telefone, cidade, estado } = clienteData;
    const [row] = await pool.execute(
      `UPDATE clientes SET
        nome     = ?,
        email    = ?,
        telefone = ?,
        cidade   = ?,
        estado   = ?
       WHERE id_cliente = ?;`,
      [nome, email, telefone, cidade, estado, id]
    );
    return row;
  }

  async deleteCliente(id) {
    const [row] = await pool.execute(
      "DELETE FROM clientes WHERE id_cliente = ?;",
      [id]
    );
    return row;
  }
}

export default new ClientesModel();
```

---

**Arquivo: `src/models/categoriaModel.js`**
```javascript
import pool from "../database/database.js";

class CategoriasModel {
  async showCategorias() {
    const [rows] = await pool.execute("SELECT * FROM categorias;");
    return rows;
  }

  async getCategoriaById(id) {
    const [rows] = await pool.execute(
      "SELECT * FROM categorias WHERE id_categoria = ?;",
      [id]
    );
    return rows;
  }

  async createCategoria(categoriaData) {
    const { categoria } = categoriaData;
    const [row] = await pool.execute(
      "INSERT INTO categorias (categoria) VALUES (?);",
      [categoria]
    );
    return row;
  }

  async updateCategoria(id, categoriaData) {
    const { categoria } = categoriaData;
    const [row] = await pool.execute(
      "UPDATE categorias SET categoria = ? WHERE id_categoria = ?;",
      [categoria, id]
    );
    return row;
  }

  async deleteCategoria(id) {
    const [row] = await pool.execute(
      "DELETE FROM categorias WHERE id_categoria = ?;",
      [id]
    );
    return row;
  }
}

export default new CategoriasModel();
```

---

**Arquivo: `src/models/editoraModel.js`**
```javascript
import pool from "../database/database.js";

class EditorasModel {
  async showEditoras() {
    const [rows] = await pool.execute("SELECT * FROM editoras;");
    return rows;
  }

  async getEditoraById(id) {
    const [rows] = await pool.execute(
      "SELECT * FROM editoras WHERE id_editora = ?;",
      [id]
    );
    return rows;
  }

  async createEditora(editoraData) {
    const { nome, email, telefone } = editoraData;
    const [row] = await pool.execute(
      "INSERT INTO editoras (nome, email, telefone) VALUES (?, ?, ?);",
      [nome, email, telefone]
    );
    return row;
  }

  async updateEditora(id, editoraData) {
    const { nome, email, telefone } = editoraData;
    const [row] = await pool.execute(
      `UPDATE editoras SET
        nome     = ?,
        email    = ?,
        telefone = ?
       WHERE id_editora = ?;`,
      [nome, email, telefone, id]
    );
    return row;
  }

  async deleteEditora(id) {
    const [row] = await pool.execute(
      "DELETE FROM editoras WHERE id_editora = ?;",
      [id]
    );
    return row;
  }
}

export default new EditorasModel();
```

---

**Arquivo: `src/models/livroModel.js`**
```javascript
import pool from "../database/database.js";

class LivrosModel {
  async showLivros() {
    const [rows] = await pool.execute(
      `SELECT l.*,
              c.categoria,
              e.nome AS editora
       FROM livros l
       JOIN categorias c ON l.id_categoria = c.id_categoria
       JOIN editoras   e ON l.id_editora   = e.id_editora;`
    );
    return rows;
  }

  async getLivroById(id) {
    const [rows] = await pool.execute(
      "SELECT * FROM livros WHERE id_livro = ?;",
      [id]
    );
    return rows;
  }

  async createLivro(livroData) {
    const { titulo, autor, ano_publicacao, preco, id_editora, id_categoria } = livroData;
    const [row] = await pool.execute(
      "INSERT INTO livros (titulo, autor, ano_publicacao, preco, id_editora, id_categoria) VALUES (?, ?, ?, ?, ?, ?);",
      [titulo, autor, ano_publicacao, preco, id_editora, id_categoria]
    );
    return row;
  }

  async updateLivro(id, livroData) {
    const { titulo, autor, ano_publicacao, preco, id_editora, id_categoria } = livroData;
    const [row] = await pool.execute(
      `UPDATE livros SET
        titulo         = ?,
        autor          = ?,
        ano_publicacao = ?,
        preco          = ?,
        id_editora     = ?,
        id_categoria   = ?
       WHERE id_livro = ?;`,
      [titulo, autor, ano_publicacao, preco, id_editora, id_categoria, id]
    );
    return row;
  }

  async deleteLivro(id) {
    const [row] = await pool.execute(
      "DELETE FROM livros WHERE id_livro = ?;",
      [id]
    );
    return row;
  }
}

export default new LivrosModel();
```

---

**Arquivo: `src/models/compraModel.js`**
```javascript
import pool from "../database/database.js";

class ComprasModel {
  async showCompras() {
    const [rows] = await pool.execute(
      `SELECT cp.*,
              l.titulo  AS livro,
              cl.nome   AS cliente
       FROM compras cp
       JOIN livros   l  ON cp.id_livro   = l.id_livro
       JOIN clientes cl ON cp.id_cliente = cl.id_cliente;`
    );
    return rows;
  }

  async getCompraById(id) {
    const [rows] = await pool.execute(
      "SELECT * FROM compras WHERE id_compra = ?;",
      [id]
    );
    return rows;
  }

  async createCompra(compraData) {
    const { qtde, valor, desconto, id_livro, id_cliente } = compraData;
    const [row] = await pool.execute(
      "INSERT INTO compras (qtde, valor, desconto, id_livro, id_cliente) VALUES (?, ?, ?, ?, ?);",
      [qtde, valor, desconto, id_livro, id_cliente]
    );
    return row;
  }

  async updateCompra(id, compraData) {
    const { qtde, valor, desconto, id_livro, id_cliente } = compraData;
    const [row] = await pool.execute(
      `UPDATE compras SET
        qtde       = ?,
        valor      = ?,
        desconto   = ?,
        id_livro   = ?,
        id_cliente = ?
       WHERE id_compra = ?;`,
      [qtde, valor, desconto, id_livro, id_cliente, id]
    );
    return row;
  }

  async deleteCompra(id) {
    const [row] = await pool.execute(
      "DELETE FROM compras WHERE id_compra = ?;",
      [id]
    );
    return row;
  }
}

export default new ComprasModel();
```

---

**16 -** Criar os Controllers em `src/controllers/`. Nesta versão os métodos são `async` e usam `await` diretamente, **sem try/catch**:

**Arquivo: `src/controllers/clienteController.js`**
```javascript
import clientesModel from "../models/clienteModel.js";

class ClientesController {
  async showClientes(req, res) {
    const clientes = await clientesModel.showClientes();
    res.json(clientes);
  }

  async getClienteById(req, res) {
    const { id } = req.params;
    const cliente = await clientesModel.getClienteById(id);
    if (cliente.length === 0) {
      return res.status(404).json({ message: "Cliente não encontrado." });
    }
    res.json(cliente[0]);
  }

  async createCliente(req, res) {
    const result = await clientesModel.createCliente(req.body);
    res.status(201).json({ message: "Cliente criado com sucesso.", id: result.insertId });
  }

  async updateCliente(req, res) {
    const { id } = req.params;
    await clientesModel.updateCliente(id, req.body);
    res.json({ message: "Cliente atualizado com sucesso." });
  }

  async deleteCliente(req, res) {
    const { id } = req.params;
    await clientesModel.deleteCliente(id);
    res.json({ message: "Cliente deletado com sucesso." });
  }
}

export default new ClientesController();
```

---

**Arquivo: `src/controllers/categoriaController.js`**
```javascript
import categoriasModel from "../models/categoriaModel.js";

class CategoriasController {
  async showCategorias(req, res) {
    const categorias = await categoriasModel.showCategorias();
    res.json(categorias);
  }

  async getCategoriaById(req, res) {
    const { id } = req.params;
    const categoria = await categoriasModel.getCategoriaById(id);
    if (categoria.length === 0) {
      return res.status(404).json({ message: "Categoria não encontrada." });
    }
    res.json(categoria[0]);
  }

  async createCategoria(req, res) {
    const result = await categoriasModel.createCategoria(req.body);
    res.status(201).json({ message: "Categoria criada com sucesso.", id: result.insertId });
  }

  async updateCategoria(req, res) {
    const { id } = req.params;
    await categoriasModel.updateCategoria(id, req.body);
    res.json({ message: "Categoria atualizada com sucesso." });
  }

  async deleteCategoria(req, res) {
    const { id } = req.params;
    await categoriasModel.deleteCategoria(id);
    res.json({ message: "Categoria deletada com sucesso." });
  }
}

export default new CategoriasController();
```

---

**Arquivo: `src/controllers/editoraController.js`**
```javascript
import editorasModel from "../models/editoraModel.js";

class EditorasController {
  async showEditoras(req, res) {
    const editoras = await editorasModel.showEditoras();
    res.json(editoras);
  }

  async getEditoraById(req, res) {
    const { id } = req.params;
    const editora = await editorasModel.getEditoraById(id);
    if (editora.length === 0) {
      return res.status(404).json({ message: "Editora não encontrada." });
    }
    res.json(editora[0]);
  }

  async createEditora(req, res) {
    const result = await editorasModel.createEditora(req.body);
    res.status(201).json({ message: "Editora criada com sucesso.", id: result.insertId });
  }

  async updateEditora(req, res) {
    const { id } = req.params;
    await editorasModel.updateEditora(id, req.body);
    res.json({ message: "Editora atualizada com sucesso." });
  }

  async deleteEditora(req, res) {
    const { id } = req.params;
    await editorasModel.deleteEditora(id);
    res.json({ message: "Editora deletada com sucesso." });
  }
}

export default new EditorasController();
```

---

**Arquivo: `src/controllers/livroController.js`**
```javascript
import livrosModel from "../models/livroModel.js";

class LivrosController {
  async showLivros(req, res) {
    const livros = await livrosModel.showLivros();
    res.json(livros);
  }

  async getLivroById(req, res) {
    const { id } = req.params;
    const livro = await livrosModel.getLivroById(id);
    if (livro.length === 0) {
      return res.status(404).json({ message: "Livro não encontrado." });
    }
    res.json(livro[0]);
  }

  async createLivro(req, res) {
    const result = await livrosModel.createLivro(req.body);
    res.status(201).json({ message: "Livro criado com sucesso.", id: result.insertId });
  }

  async updateLivro(req, res) {
    const { id } = req.params;
    await livrosModel.updateLivro(id, req.body);
    res.json({ message: "Livro atualizado com sucesso." });
  }

  async deleteLivro(req, res) {
    const { id } = req.params;
    await livrosModel.deleteLivro(id);
    res.json({ message: "Livro deletado com sucesso." });
  }
}

export default new LivrosController();
```

---

**Arquivo: `src/controllers/compraController.js`**
```javascript
import comprasModel from "../models/compraModel.js";

class ComprasController {
  async showCompras(req, res) {
    const compras = await comprasModel.showCompras();
    res.json(compras);
  }

  async getCompraById(req, res) {
    const { id } = req.params;
    const compra = await comprasModel.getCompraById(id);
    if (compra.length === 0) {
      return res.status(404).json({ message: "Compra não encontrada." });
    }
    res.json(compra[0]);
  }

  async createCompra(req, res) {
    const result = await comprasModel.createCompra(req.body);
    res.status(201).json({ message: "Compra registrada com sucesso.", id: result.insertId });
  }

  async updateCompra(req, res) {
    const { id } = req.params;
    await comprasModel.updateCompra(id, req.body);
    res.json({ message: "Compra atualizada com sucesso." });
  }

  async deleteCompra(req, res) {
    const { id } = req.params;
    await comprasModel.deleteCompra(id);
    res.json({ message: "Compra deletada com sucesso." });
  }
}

export default new ComprasController();
```

---

**17 -** Criar os arquivos de Middleware de validação em `src/middlewares/`. Cada middleware é uma função que recebe `(req, res, next)`, valida os campos do `req.body` antes de chegar no controller, e chama `next()` apenas se tudo estiver correto. Caso contrário, retorna `400` com a lista de erros:

> 💡 **O que é `next()`?**
> É uma função do Express que passa o controle para o próximo passo da requisição — neste caso, o controller. Se `next()` não for chamado, a requisição para no middleware e nunca chega ao controller.
>
> 💡 **Por que usar um array de erros?**
> Ao acumular todos os erros antes de retornar, o cliente recebe todas as mensagens de uma só vez, em vez de corrigir um campo por vez.

**Arquivo: `src/middlewares/clienteMiddleware.js`**
```javascript
const validateCliente = (req, res, next) => {
  const { nome, email, telefone, estado } = req.body;
  const errors = [];

  if (!nome || nome.trim() === "") {
    errors.push("O campo nome é obrigatório.");
  } else if (nome.trim().length > 100) {
    errors.push("O campo nome deve ter no máximo 100 caracteres.");
  }

  if (!email || email.trim() === "") {
    errors.push("O campo email é obrigatório.");
  } else {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
      errors.push("O email informado não é válido.");
    } else if (email.trim().length > 100) {
      errors.push("O campo email deve ter no máximo 100 caracteres.");
    }
  }

  if (telefone && telefone.trim().length > 20) {
    errors.push("O campo telefone deve ter no máximo 20 caracteres.");
  }

  if (estado && estado.trim().length !== 2) {
    errors.push("O campo estado deve ter exatamente 2 caracteres (ex: SP, RJ).");
  }

  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validateCliente;
```

---

**Arquivo: `src/middlewares/categoriaMiddleware.js`**
```javascript
const validateCategoria = (req, res, next) => {
  const { categoria } = req.body;
  const errors = [];

  if (!categoria || categoria.trim() === "") {
    errors.push("O campo categoria é obrigatório.");
  } else if (categoria.trim().length > 100) {
    errors.push("O campo categoria deve ter no máximo 100 caracteres.");
  }

  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validateCategoria;
```

---

**Arquivo: `src/middlewares/editoraMiddleware.js`**
```javascript
const validateEditora = (req, res, next) => {
  const { nome, email, telefone } = req.body;
  const errors = [];

  if (!nome || nome.trim() === "") {
    errors.push("O campo nome é obrigatório.");
  } else if (nome.trim().length > 100) {
    errors.push("O campo nome deve ter no máximo 100 caracteres.");
  }

  if (!email || email.trim() === "") {
    errors.push("O campo email é obrigatório.");
  } else {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
      errors.push("O email informado não é válido.");
    } else if (email.trim().length > 100) {
      errors.push("O campo email deve ter no máximo 100 caracteres.");
    }
  }

  if (telefone && telefone.trim().length > 20) {
    errors.push("O campo telefone deve ter no máximo 20 caracteres.");
  }

  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validateEditora;
```

---

**Arquivo: `src/middlewares/livroMiddleware.js`**
```javascript
const validateLivro = (req, res, next) => {
  const { titulo, autor, ano_publicacao, preco, id_editora, id_categoria } = req.body;
  const errors = [];

  if (!titulo || titulo.trim() === "") {
    errors.push("O campo titulo é obrigatório.");
  } else if (titulo.trim().length > 150) {
    errors.push("O campo titulo deve ter no máximo 150 caracteres.");
  }

  if (!autor || autor.trim() === "") {
    errors.push("O campo autor é obrigatório.");
  } else if (autor.trim().length > 100) {
    errors.push("O campo autor deve ter no máximo 100 caracteres.");
  }

  if (ano_publicacao !== undefined && ano_publicacao !== "") {
    const ano = Number(ano_publicacao);
    const anoAtual = new Date().getFullYear();
    if (!Number.isInteger(ano) || ano < 1000 || ano > anoAtual) {
      errors.push(`O campo ano_publicacao deve ser um ano válido entre 1000 e ${anoAtual}.`);
    }
  }

  if (preco === undefined || preco === "") {
    errors.push("O campo preco é obrigatório.");
  } else if (isNaN(Number(preco)) || Number(preco) < 0) {
    errors.push("O campo preco deve ser um número positivo.");
  }

  if (!id_editora) {
    errors.push("O campo id_editora é obrigatório.");
  } else if (!Number.isInteger(Number(id_editora)) || Number(id_editora) <= 0) {
    errors.push("O campo id_editora deve ser um número inteiro positivo.");
  }

  if (!id_categoria) {
    errors.push("O campo id_categoria é obrigatório.");
  } else if (!Number.isInteger(Number(id_categoria)) || Number(id_categoria) <= 0) {
    errors.push("O campo id_categoria deve ser um número inteiro positivo.");
  }

  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validateLivro;
```

---

**Arquivo: `src/middlewares/compraMiddleware.js`**
```javascript
const validateCompra = (req, res, next) => {
  const { qtde, valor, desconto, id_livro, id_cliente } = req.body;
  const errors = [];

  if (qtde === undefined || qtde === "") {
    errors.push("O campo qtde é obrigatório.");
  } else if (!Number.isInteger(Number(qtde)) || Number(qtde) <= 0) {
    errors.push("O campo qtde deve ser um número inteiro positivo.");
  }

  if (valor === undefined || valor === "") {
    errors.push("O campo valor é obrigatório.");
  } else if (isNaN(Number(valor)) || Number(valor) < 0) {
    errors.push("O campo valor deve ser um número positivo.");
  }

  if (desconto !== undefined && desconto !== "") {
    if (isNaN(Number(desconto)) || Number(desconto) < 0) {
      errors.push("O campo desconto deve ser um número positivo ou zero.");
    }
  }

  if (!id_livro) {
    errors.push("O campo id_livro é obrigatório.");
  } else if (!Number.isInteger(Number(id_livro)) || Number(id_livro) <= 0) {
    errors.push("O campo id_livro deve ser um número inteiro positivo.");
  }

  if (!id_cliente) {
    errors.push("O campo id_cliente é obrigatório.");
  } else if (!Number.isInteger(Number(id_cliente)) || Number(id_cliente) <= 0) {
    errors.push("O campo id_cliente deve ser um número inteiro positivo.");
  }

  if (errors.length > 0) {
    return res.status(400).json({ errors });
  }

  next();
};

export default validateCompra;
```

---

**18 -** Criar os arquivos de Rotas em `src/routes/`. Nesta versão as rotas importam os middlewares e os aplicam **apenas** nos métodos `POST` e `PUT`, pois são eles que recebem dados no body:

**Arquivo: `src/routes/clienteRoutes.js`**
```javascript
import { Router } from "express";
import clientesController from "../controllers/clienteController.js";
import validateCliente from "../middlewares/clienteMiddleware.js";

const router = Router();

router.get("/",       (req, res) => clientesController.showClientes(req, res));
router.get("/:id",    (req, res) => clientesController.getClienteById(req, res));
router.post("/",      validateCliente, (req, res) => clientesController.createCliente(req, res));
router.put("/:id",    validateCliente, (req, res) => clientesController.updateCliente(req, res));
router.delete("/:id", (req, res) => clientesController.deleteCliente(req, res));

export default router;
```

**Arquivo: `src/routes/categoriaRoutes.js`**
```javascript
import { Router } from "express";
import categoriasController from "../controllers/categoriaController.js";
import validateCategoria from "../middlewares/categoriaMiddleware.js";

const router = Router();

router.get("/",       (req, res) => categoriasController.showCategorias(req, res));
router.get("/:id",    (req, res) => categoriasController.getCategoriaById(req, res));
router.post("/",      validateCategoria, (req, res) => categoriasController.createCategoria(req, res));
router.put("/:id",    validateCategoria, (req, res) => categoriasController.updateCategoria(req, res));
router.delete("/:id", (req, res) => categoriasController.deleteCategoria(req, res));

export default router;
```

**Arquivo: `src/routes/editoraRoutes.js`**
```javascript
import { Router } from "express";
import editorasController from "../controllers/editoraController.js";
import validateEditora from "../middlewares/editoraMiddleware.js";

const router = Router();

router.get("/",       (req, res) => editorasController.showEditoras(req, res));
router.get("/:id",    (req, res) => editorasController.getEditoraById(req, res));
router.post("/",      validateEditora, (req, res) => editorasController.createEditora(req, res));
router.put("/:id",    validateEditora, (req, res) => editorasController.updateEditora(req, res));
router.delete("/:id", (req, res) => editorasController.deleteEditora(req, res));

export default router;
```

**Arquivo: `src/routes/livroRoutes.js`**
```javascript
import { Router } from "express";
import livrosController from "../controllers/livroController.js";
import validateLivro from "../middlewares/livroMiddleware.js";

const router = Router();

router.get("/",       (req, res) => livrosController.showLivros(req, res));
router.get("/:id",    (req, res) => livrosController.getLivroById(req, res));
router.post("/",      validateLivro, (req, res) => livrosController.createLivro(req, res));
router.put("/:id",    validateLivro, (req, res) => livrosController.updateLivro(req, res));
router.delete("/:id", (req, res) => livrosController.deleteLivro(req, res));

export default router;
```

**Arquivo: `src/routes/compraRoutes.js`**
```javascript
import { Router } from "express";
import comprasController from "../controllers/compraController.js";
import validateCompra from "../middlewares/compraMiddleware.js";

const router = Router();

router.get("/",       (req, res) => comprasController.showCompras(req, res));
router.get("/:id",    (req, res) => comprasController.getCompraById(req, res));
router.post("/",      validateCompra, (req, res) => comprasController.createCompra(req, res));
router.put("/:id",    validateCompra, (req, res) => comprasController.updateCompra(req, res));
router.delete("/:id", (req, res) => comprasController.deleteCompra(req, res));

export default router;
```

---

**19 -** O `server.js` já foi configurado no Passo 13 com todas as rotas registradas. Verifique se os nomes dos arquivos nos `import` estão corretos, incluindo a extensão `.js`.

---

**20 -** Iniciar o servidor em modo de desenvolvimento:

```bash
npm run dev
```

---

**21 -** Testar os endpoints com Insomnia ou Postman. Agora inclua também testes de validação enviando dados inválidos ou campos em falta:

```
GET    http://localhost:3000/clientes       → lista todos os clientes
GET    http://localhost:3000/clientes/1     → busca cliente por ID
POST   http://localhost:3000/clientes       → cria novo cliente (body JSON)
PUT    http://localhost:3000/clientes/1     → atualiza cliente (body JSON)
DELETE http://localhost:3000/clientes/1     → remove cliente

* O mesmo padrão se aplica para: /categorias, /editoras, /livros, /compras
```

**Exemplos de body válido para POST /clientes:**
```json
{
  "nome": "Maria Souza",
  "email": "maria@email.com",
  "telefone": "11999990000",
  "cidade": "São Paulo",
  "estado": "SP"
}
```

**Resposta esperada (201):**
```json
{ "message": "Cliente criado com sucesso.", "id": 1 }
```

**Exemplo de body inválido — campos obrigatórios faltando:**
```json
{
  "telefone": "11999990000"
}
```

**Resposta esperada (400) — middleware barrou antes do controller:**
```json
{
  "errors": [
    "O campo nome é obrigatório.",
    "O campo email é obrigatório."
  ]
}
```

**Exemplo de body inválido — email com formato incorreto e estado com mais de 2 chars:**
```json
{
  "nome": "João",
  "email": "joao-email-invalido",
  "estado": "SPP"
}
```

**Resposta esperada (400):**
```json
{
  "errors": [
    "O email informado não é válido.",
    "O campo estado deve ter exatamente 2 caracteres (ex: SP, RJ)."
  ]
}
```

---

## Fluxo completo com Middleware

```
Requisição HTTP  (POST /clientes  body: { nome, email, ... })
      ↓
   Routes              → identifica a rota e chama o middleware primeiro
      ↓
  Middleware           → valida os campos do body
      ↓ next()              ↓ errors.length > 0
  Controller       ←   retorna 400 com lista de erros (para aqui)
      ↓
    Model
      ↓
   MySQL DB
```

---

## Comparativo: Controller sem try/catch vs com try/catch

Veja a diferença entre as duas abordagens olhando apenas o método `showClientes`:

**Sem try/catch** (este arquivo):
```javascript
async showClientes(req, res) {
  const clientes = await clientesModel.showClientes();
  res.json(clientes);
}
```

**Com try/catch** (arquivo `passo_a_passo_com_codigo.md`):
```javascript
async showClientes(req, res) {
  try {
    const clientes = await clientesModel.showClientes();
    res.json(clientes);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
}
```

| | Sem try/catch | Com try/catch |
|---|---|---|
| **Leitura** | Mais simples e direta | Ligeiramente mais verbosa |
| **Erro de banco** | Servidor trava / sem resposta ao cliente | Retorna `500` com mensagem de erro |
| **Indicado para** | Aprendizado do fluxo principal | Projetos reais e em produção |

> ⚠️ **Atenção:** a versão sem `try/catch` é excelente para entender o fluxo do código, mas em um projeto real sempre use `try/catch` nos controllers para garantir que erros inesperados retornem uma resposta adequada ao cliente em vez de travar o servidor.

---

*Projeto concluído! API REST da Livraria Online funcionando.*
