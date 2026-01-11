# Cadastro de Produtos - CRUD ASP.NET Core MVC

Um sistema completo de **Cadastro de Produtos** desenvolvido em **ASP.NET Core MVC** com **Entity Framework Core** e **SQL Server Express**, implementando operações CRUD (Create, Read, Update, Delete) de forma robusta e escalável.

## Visão Geral

Este projeto demonstra a implementação de um sistema de gerenciamento de produtos utilizando a arquitetura **MVC (Model-View-Controller)** do ASP.NET Core. O sistema permite o cadastro completo de produtos com validações, interface responsiva e persistência de dados em banco relacional.

## Arquitetura e Padrões

### Arquitetura MVC
- **Model**: Representação de dados e regras de negócio (`Produto.cs`)
- **View**: Interface do usuário responsiva com Bootstrap
- **Controller**: Lógica de controle e coordenação (`ProductsController.cs`)

### Padrões Implementados
- **Repository Pattern**: Abstração de acesso a dados via `AppDbContext`
- **Dependency Injection**: Injeção de dependências nativa do ASP.NET Core
- **Entity Framework Code-First**: Mapeamento objeto-relacional
- **Data Annotations**: Validações declarativas nos modelos

## Tecnologias e Frameworks

| Tecnologia | Versão | Descrição |
|------------|--------|-----------|
| **ASP.NET Core** | 10.0 | Framework web principal |
| **Entity Framework Core** | 10.0 | ORM para acesso a dados |
| **SQL Server Express** | 2022+ | Banco de dados relacional |
| **Bootstrap** | 5.x | Framework CSS responsivo |
| **jQuery** | 3.x | Biblioteca JavaScript |
| **jQuery Validation** | - | Validação client-side |
| **C#** | 12.0 | Linguagem de programação |

## Pré-requisitos

### Sistema Operacional
- Windows 10/11 (recomendado para SQL Server Express)
- Linux/macOS (com SQL Server em container Docker)

### Software Necessário
1. **.NET SDK** 10.0 ou superior
   ```bash
   # Verificar instalação
   dotnet --version
   ```

2. **SQL Server Express** 2022 ou superior
   - Download: https://www.microsoft.com/sql-server/sql-server-downloads
   - Instalar como **SQLEXPRESS** (nome padrão da instância)

3. **Visual Studio 2022** ou **VS Code** (opcional, mas recomendado)

### Verificação da Instalação
```bash
# Verificar .NET SDK
dotnet --info

# Verificar SQL Server (via SQLCMD ou SSMS)
sqlcmd -S .\SQLEXPRESS -Q "SELECT @@VERSION"
```

## Instalação e Configuração

### 1. Clonagem do Repositório
```bash
git clone <repository-url>
cd CadastroProdutos
```

### 2. Restauração de Pacotes
```bash
cd CrudApp
dotnet restore
```

### 3. Configuração do Banco de Dados

#### Connection String (appsettings.json)
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\SQLEXPRESS;Database=CadastroProdutosDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

**Parâmetros da Connection String:**
- `Server=.\\SQLEXPRESS`: Instância local do SQL Server Express
- `Database=CadastroProdutosDb`: Nome do banco de dados
- `Trusted_Connection=True`: Autenticação integrada do Windows
- `TrustServerCertificate=True`: Confiar no certificado do servidor

### 4. Criação do Banco de Dados
O banco é criado automaticamente na primeira execução via `EnsureCreated()`.

**Nota:** Para produção, considere usar migrações:
```bash
# Instalar ferramentas EF (se necessário)
dotnet tool install --global dotnet-ef

# Criar migração
dotnet ef migrations add InitialCreate

# Aplicar migração
dotnet ef database update
```

## Execução

### Modo Desenvolvimento
```bash
cd CrudApp
dotnet run
```

### Acesso à Aplicação
- **URL Local**: `https://localhost:5001`
- **URL HTTP**: `http://localhost:5000`
- **Página Inicial**: `/` ou `/Home/Index`
- **CRUD Produtos**: `/Products` ou `/Products/Index`

### Build para Produção
```bash
# Build otimizado
dotnet build --configuration Release

# Publicação
dotnet publish --configuration Release --output ./publish
```

## Estrutura do Projeto

```
CrudApp/
├── Controllers/
│   ├── HomeController.cs          # Controller da página inicial
│   └── ProductsController.cs      # Controller CRUD de produtos
├── Data/
│   └── AppDbContext.cs           # Contexto do Entity Framework
├── Models/
│   ├── ErrorViewModel.cs         # Modelo de erro
│   └── Produto.cs                # Modelo de domínio Produto
├── Views/
│   ├── Home/
│   │   ├── Index.cshtml          # Página inicial
│   │   └── Privacy.cshtml        # Página de privacidade
│   ├── Products/                 # Views do CRUD
│   │   ├── Index.cshtml          # Listagem de produtos
│   │   ├── Create.cshtml         # Formulário de criação
│   │   ├── Edit.cshtml           # Formulário de edição
│   │   ├── Details.cshtml        # Visualização detalhada
│   │   └── Delete.cshtml         # Confirmação de exclusão
│   └── Shared/
│       ├── _Layout.cshtml        # Layout principal
│       └── _ValidationScriptsPartial.cshtml
├── wwwroot/                      # Arquivos estáticos
│   ├── css/
│   ├── js/
│   └── lib/                      # Bibliotecas client-side
├── appsettings.json              # Configurações da aplicação
├── Program.cs                    # Configuração da aplicação
├── Properties/
│   └── launchSettings.json       # Configurações de inicialização
└── CrudApp.csproj               # Arquivo de projeto
```

## Funcionalidades

### CRUD Completo de Produtos

#### Criar Produto (`POST /Products/Create`)
- Formulário validado com campos obrigatórios
- Validações client e server-side
- Prevenção de ataques CSRF com AntiForgeryToken

#### Listar Produtos (`GET /Products`)
- Tabela responsiva com paginação implícita
- Links para ações: Editar, Detalhes, Excluir
- Ordenação por data de cadastro (mais recente primeiro)

#### Editar Produto (`GET/POST /Products/Edit/{id}`)
- Carregamento de dados existentes
- Mesmas validações do formulário de criação
- Controle de concorrência otimizado

#### Visualizar Detalhes (`GET /Products/Details/{id}`)
- Exibição completa das informações do produto
- Layout otimizado para leitura

#### Excluir Produto (`GET/POST /Products/Delete/{id}`)
- Confirmação em duas etapas
- Prevenção de exclusões acidentais

### Validações Implementadas

```csharp
public class Produto
{
    [Required(ErrorMessage = "O nome é obrigatório")]
    [StringLength(100, ErrorMessage = "O nome deve ter no máximo 100 caracteres")]
    public string Nome { get; set; }

    [StringLength(500, ErrorMessage = "A descrição deve ter no máximo 500 caracteres")]
    public string Descricao { get; set; }

    [Required(ErrorMessage = "O preço é obrigatório")]
    [Range(0.01, double.MaxValue, ErrorMessage = "O preço deve ser maior que zero")]
    public decimal Preco { get; set; }

    [Required(ErrorMessage = "A quantidade é obrigatória")]
    [Range(0, int.MaxValue, ErrorMessage = "A quantidade deve ser maior ou igual a zero")]
    public int Quantidade { get; set; }

    [Display(Name = "Data de Cadastro")]
    public DateTime DataCadastro { get; set; } = DateTime.Now;
}
```

## Modelo de Dados

### Tabela Produtos
```sql
CREATE TABLE [dbo].[Produtos] (
    [Id]              INT             IDENTITY (1, 1) NOT NULL,
    [Nome]            NVARCHAR (100)  NOT NULL,
    [Descricao]       NVARCHAR (500)  NULL,
    [Preco]           DECIMAL (18, 2) NOT NULL,
    [Quantidade]      INT             NOT NULL,
    [DataCadastro]    DATETIME2 (7)   NOT NULL,
    CONSTRAINT [PK_Produtos] PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

### Relacionamentos
- **Nenhum relacionamento** definido (estrutura simples)
- Chave primária: `Id` (auto-incremento)
- Índices automáticos criados pelo EF Core

## Configurações Técnicas

### appsettings.json
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "..."
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

### Program.cs
```csharp
var builder = WebApplication.CreateBuilder(args);

// Serviços registrados
builder.Services.AddControllersWithViews();
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Inicialização
var app = builder.Build();

// Criação automática do banco
using (var scope = app.Services.CreateScope())
{
    var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    dbContext.Database.EnsureCreated();
}

// Configuração do pipeline
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```
