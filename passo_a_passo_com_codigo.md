# Livraria Online
## Passo a Passo com Código — Backend Node.js + MySQL
*(Gabarito — Referência para o Professor)*

> Esta versão utiliza **ES Modules** (`import`/`export`), **classes**, **async/await** e **try/catch** — abordagem moderna e mais próxima do que se usa em projetos reais.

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

**12 -** Abrir o `package.json` e atualizar a seção `"scripts"`. Como vamos usar ES Modules, também é necessário adicionar `"type": "module"`:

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

> ⚠️ O campo `"type": "module"` é obrigatório para usar a sintaxe `import`/`export` no Node.js. Sem ele, o Node interpreta os arquivos como CommonJS e os `import` causam erro.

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

> 💡 Usamos `mysql2/promise` para ter suporte nativo a `async/await`, e `createPool()` em vez de `createConnection()` para gerenciar múltiplas conexões simultâneas com eficiência.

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

**15 -** Criar os Models em `src/models/`. Cada model é uma **classe** com métodos `async` que executam as queries e retornam os dados diretamente — sem callbacks:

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
        titulo        = ?,
        autor         = ?,
        ano_publicacao = ?,
        preco         = ?,
        id_editora    = ?,
        id_categoria  = ?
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
              l.titulo        AS livro,
              cl.nome         AS cliente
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

**16 -** Criar os Controllers em `src/controllers/`. Cada controller é uma **classe** com métodos `async` que usam `try/catch` para tratar erros:

> 💡 O `try/catch` substitui o antigo `if (err)` dos callbacks. Qualquer erro lançado pelo `await` dentro do `try` é capturado automaticamente pelo `catch`.

**Arquivo: `src/controllers/clienteController.js`**
```javascript
import clientesModel from "../models/clienteModel.js";

class ClientesController {
  async showClientes(req, res) {
    try {
      const clientes = await clientesModel.showClientes();
      res.json(clientes);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async getClienteById(req, res) {
    try {
      const { id } = req.params;
      const cliente = await clientesModel.getClienteById(id);
      if (cliente.length === 0) {
        return res.status(404).json({ message: "Cliente não encontrado." });
      }
      res.json(cliente[0]);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async createCliente(req, res) {
    try {
      const result = await clientesModel.createCliente(req.body);
      res.status(201).json({ message: "Cliente criado com sucesso.", id: result.insertId });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async updateCliente(req, res) {
    try {
      const { id } = req.params;
      await clientesModel.updateCliente(id, req.body);
      res.json({ message: "Cliente atualizado com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async deleteCliente(req, res) {
    try {
      const { id } = req.params;
      await clientesModel.deleteCliente(id);
      res.json({ message: "Cliente deletado com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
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
    try {
      const categorias = await categoriasModel.showCategorias();
      res.json(categorias);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async getCategoriaById(req, res) {
    try {
      const { id } = req.params;
      const categoria = await categoriasModel.getCategoriaById(id);
      if (categoria.length === 0) {
        return res.status(404).json({ message: "Categoria não encontrada." });
      }
      res.json(categoria[0]);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async createCategoria(req, res) {
    try {
      const result = await categoriasModel.createCategoria(req.body);
      res.status(201).json({ message: "Categoria criada com sucesso.", id: result.insertId });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async updateCategoria(req, res) {
    try {
      const { id } = req.params;
      await categoriasModel.updateCategoria(id, req.body);
      res.json({ message: "Categoria atualizada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async deleteCategoria(req, res) {
    try {
      const { id } = req.params;
      await categoriasModel.deleteCategoria(id);
      res.json({ message: "Categoria deletada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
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
    try {
      const editoras = await editorasModel.showEditoras();
      res.json(editoras);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async getEditoraById(req, res) {
    try {
      const { id } = req.params;
      const editora = await editorasModel.getEditoraById(id);
      if (editora.length === 0) {
        return res.status(404).json({ message: "Editora não encontrada." });
      }
      res.json(editora[0]);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async createEditora(req, res) {
    try {
      const result = await editorasModel.createEditora(req.body);
      res.status(201).json({ message: "Editora criada com sucesso.", id: result.insertId });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async updateEditora(req, res) {
    try {
      const { id } = req.params;
      await editorasModel.updateEditora(id, req.body);
      res.json({ message: "Editora atualizada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async deleteEditora(req, res) {
    try {
      const { id } = req.params;
      await editorasModel.deleteEditora(id);
      res.json({ message: "Editora deletada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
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
    try {
      const livros = await livrosModel.showLivros();
      res.json(livros);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async getLivroById(req, res) {
    try {
      const { id } = req.params;
      const livro = await livrosModel.getLivroById(id);
      if (livro.length === 0) {
        return res.status(404).json({ message: "Livro não encontrado." });
      }
      res.json(livro[0]);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async createLivro(req, res) {
    try {
      const result = await livrosModel.createLivro(req.body);
      res.status(201).json({ message: "Livro criado com sucesso.", id: result.insertId });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async updateLivro(req, res) {
    try {
      const { id } = req.params;
      await livrosModel.updateLivro(id, req.body);
      res.json({ message: "Livro atualizado com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async deleteLivro(req, res) {
    try {
      const { id } = req.params;
      await livrosModel.deleteLivro(id);
      res.json({ message: "Livro deletado com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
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
    try {
      const compras = await comprasModel.showCompras();
      res.json(compras);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async getCompraById(req, res) {
    try {
      const { id } = req.params;
      const compra = await comprasModel.getCompraById(id);
      if (compra.length === 0) {
        return res.status(404).json({ message: "Compra não encontrada." });
      }
      res.json(compra[0]);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async createCompra(req, res) {
    try {
      const result = await comprasModel.createCompra(req.body);
      res.status(201).json({ message: "Compra registrada com sucesso.", id: result.insertId });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async updateCompra(req, res) {
    try {
      const { id } = req.params;
      await comprasModel.updateCompra(id, req.body);
      res.json({ message: "Compra atualizada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }

  async deleteCompra(req, res) {
    try {
      const { id } = req.params;
      await comprasModel.deleteCompra(id);
      res.json({ message: "Compra deletada com sucesso." });
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
}

export default new ComprasController();
```

---

**17 -** Criar os arquivos de Rotas em `src/routes/`:

**Arquivo: `src/routes/clienteRoutes.js`**
```javascript
import { Router } from "express";
import clientesController from "../controllers/clienteController.js";

const router = Router();

router.get("/",    (req, res) => clientesController.showClientes(req, res));
router.get("/:id", (req, res) => clientesController.getClienteById(req, res));
router.post("/",   (req, res) => clientesController.createCliente(req, res));
router.put("/:id", (req, res) => clientesController.updateCliente(req, res));
router.delete("/:id", (req, res) => clientesController.deleteCliente(req, res));

export default router;
```

**Arquivo: `src/routes/categoriaRoutes.js`**
```javascript
import { Router } from "express";
import categoriasController from "../controllers/categoriaController.js";

const router = Router();

router.get("/",    (req, res) => categoriasController.showCategorias(req, res));
router.get("/:id", (req, res) => categoriasController.getCategoriaById(req, res));
router.post("/",   (req, res) => categoriasController.createCategoria(req, res));
router.put("/:id", (req, res) => categoriasController.updateCategoria(req, res));
router.delete("/:id", (req, res) => categoriasController.deleteCategoria(req, res));

export default router;
```

**Arquivo: `src/routes/editoraRoutes.js`**
```javascript
import { Router } from "express";
import editorasController from "../controllers/editoraController.js";

const router = Router();

router.get("/",    (req, res) => editorasController.showEditoras(req, res));
router.get("/:id", (req, res) => editorasController.getEditoraById(req, res));
router.post("/",   (req, res) => editorasController.createEditora(req, res));
router.put("/:id", (req, res) => editorasController.updateEditora(req, res));
router.delete("/:id", (req, res) => editorasController.deleteEditora(req, res));

export default router;
```

**Arquivo: `src/routes/livroRoutes.js`**
```javascript
import { Router } from "express";
import livrosController from "../controllers/livroController.js";

const router = Router();

router.get("/",    (req, res) => livrosController.showLivros(req, res));
router.get("/:id", (req, res) => livrosController.getLivroById(req, res));
router.post("/",   (req, res) => livrosController.createLivro(req, res));
router.put("/:id", (req, res) => livrosController.updateLivro(req, res));
router.delete("/:id", (req, res) => livrosController.deleteLivro(req, res));

export default router;
```

**Arquivo: `src/routes/compraRoutes.js`**
```javascript
import { Router } from "express";
import comprasController from "../controllers/compraController.js";

const router = Router();

router.get("/",    (req, res) => comprasController.showCompras(req, res));
router.get("/:id", (req, res) => comprasController.getCompraById(req, res));
router.post("/",   (req, res) => comprasController.createCompra(req, res));
router.put("/:id", (req, res) => comprasController.updateCompra(req, res));
router.delete("/:id", (req, res) => comprasController.deleteCompra(req, res));

export default router;
```

---

**18 -** O `server.js` já foi configurado no Passo 13 com todas as rotas registradas. Verifique se os nomes dos arquivos nos `import` estão corretos, incluindo a extensão `.js`.

---

**19 -** Iniciar o servidor em modo de desenvolvimento:

```bash
npm run dev
```

> Se tudo estiver correto, você verá no terminal:
> ```
> Servidor rodando na porta 3000
> ```

---

**20 -** Testar os endpoints com Insomnia ou Postman:

```
GET    http://localhost:3000/clientes       → lista todos os clientes
GET    http://localhost:3000/clientes/1     → busca cliente por ID
POST   http://localhost:3000/clientes       → cria novo cliente (body JSON)
PUT    http://localhost:3000/clientes/1     → atualiza cliente (body JSON)
DELETE http://localhost:3000/clientes/1     → remove cliente

* O mesmo padrão se aplica para: /categorias, /editoras, /livros, /compras
```

---

## Resumo da Arquitetura

```
Requisição HTTP
      ↓
   Routes          → define URL + método HTTP → chama o controller
      ↓
  Controllers      → recebe (req, res), chama o model com await, trata erros com try/catch
      ↓
    Models         → executa pool.execute() com async/await, retorna os dados
      ↓
   MySQL DB        → armazena e retorna os dados
```

---

## Comparativo: Callbacks vs Async/Await

| | Versão com Callbacks | Versão com Async/Await |
|---|---|---|
| **Sintaxe** | `connection.query(sql, (err, results) => {})` | `const [rows] = await pool.execute(sql)` |
| **Tratamento de erro** | `if (err) return res.status(500)...` | `try { ... } catch (error) { ... }` |
| **Retorno do model** | Passado via callback | Retornado com `return` |
| **Leitura do código** | Aninhado ("callback hell") | Sequencial, mais legível |
| **Conexão** | `mysql.createConnection()` | `mysql.createPool()` com `mysql2/promise` |
| **Módulos** | `require` / `module.exports` | `import` / `export default` |

---

*Projeto concluído! API REST da Livraria Online funcionando.*
