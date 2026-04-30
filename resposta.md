Produto 1
{
  "nome": "Notebook",
  "preco": 3500,
  "categoria": "Eletronicos",
  "estoque": 10
}

Produto 2
{
  "nome": "Camiseta",
  "preco": 50,
  "categoria": "Roupas",
  "tamanhos": ["P", "M", "G"],
  "cores": ["preto", "branco"]
}
Produto 3
{
  "nome": "Smartphone",
  "preco": 2500,
  "categoria": "Eletronicos",
  "marca": "Samsung",
  "garantia": true
}

# Aula Prática - CRUD com MongoDB (MongoDB Compass)

##  Objetivo

Compreender a flexibilidade do modelo de documentos e praticar operações CRUD utilizando o MongoDB.

---

## 1. Criação (CREATE)

### Criação do banco e coleção

Foi criado o banco de dados chamado **loja_virtual** e a coleção **produtos** utilizando o MongoDB Compass.

---

###  Inserção de um produto (Smartphone)

```json
{
  "nome": "Smartphone Galaxy A15",
  "categoria": "Eletronicos",
  "preco": 1299.90,
  "marca": "Samsung",
  "armazenamento": "128GB",
  "cor": "Azul"
}
```

---

###  Inserção de múltiplos produtos

```json
[
  {
    "nome": "MongoDB na Pratica",
    "categoria": "Livros",
    "preco": 79.90,
    "autor": "Joao Silva",
    "editora": "Tech Books",
    "paginas": 320
  },
  {
    "nome": "Camiseta Basica",
    "categoria": "Roupas",
    "preco": 49.90,
    "tamanho": "M",
    "cor": "Preta",
    "material": "Algodao"
  }
]
```

---

## 2. Leitura (READ)

###  Listar todos os produtos

Foi utilizada a visualização padrão da coleção.

---

### Produtos com preço maior que 100

```json
{ "preco": { "$gt": 100 } }
```

---

###  Produtos da categoria Eletronicos

```json
{ "categoria": "Eletronicos" }
```

---

### Exibir apenas nome e preço

```json
{ "nome": 1, "preco": 1, "_id": 0 }
```

---

##  3. Atualização (UPDATE)

###  Atualizar preço de um produto

O preço do produto **Smartphone Galaxy A15** foi atualizado diretamente na interface.

---

###  Adicionar campo estoque

Foi adicionado o campo:

```json
"estoque": 50
```

em todos os documentos.

---

###  Marcar produtos em promoção

Para produtos da categoria **Roupas**, foi adicionado:

```json
"promocao": true
```

---

##  4. Exclusão (DELETE)

### ✔ Remover um produto específico

Foi removido o produto **Camiseta Basica**.

---

###  Remover produtos de uma categoria

```json
{ "categoria": "Livros" }
```

---

## Conclusão

O MongoDB permite grande flexibilidade, pois documentos da mesma coleção podem possuir estruturas diferentes. Isso facilita o armazenamento de produtos variados sem a necessidade de um esquema fixo, tornando o banco ideal para aplicações como e-commerce.

---
