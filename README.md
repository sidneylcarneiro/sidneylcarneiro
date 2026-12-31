# Backend Developer | Python & FastAPI

Desenvolvedor Back-end com foco em **Python, FastAPI, SQL/PostgreSQL e Docker**, unindo base sólida em infraestrutura Linux e automação de processos para construir APIs seguras, testadas e prontas para produção.

---

## 🛠️ Stack Principal

- **Linguagens & Web:** Python, SQL, JavaScript, HTML5, CSS3
- **Frameworks & APIs:** FastAPI, Pydantic, SQLAlchemy, APIs REST, JWT / OAuth2
- **Banco de Dados:** PostgreSQL, SQLite, Modelagem Relacional e Otimização de Queries
- **Infraestrutura & DevOps:** Docker, Linux (Debian), Shell Script, Git, GitHub Actions (CI/CD)
- **Qualidade & Engenharia:** Pytest, Testes Unitários/Integração, Documentação OpenAPI/Swagger

---

## 🏗️ Projetos & Arquitetura

### Estoque — Sistema Web de Gestão e Controle *(Projeto Privado)*
Sistema web completo projetado e desenvolvido do zero para controle operacional, rastreabilidade e emissão de relatórios gerenciais em ambiente de produção.
- **Stack:** Python, FastAPI, PostgreSQL, HTML5, CSS3, JavaScript e Docker.
- **Arquitetura & Decisões Técnicas:**
  - Estruturação modular em camadas (`APIRouter`, regras de negócio e camada de persistência).
  - Controle de acesso com autenticação de usuários, operações completas de cadastro/edição e exclusão lógica para integridade histórica.
  - Geração automatizada de relatórios gerenciais em PDF e ambiente padronizado via containers Docker com fluxo contínuo de entrega.

### Site Estética — Template de Landing Page *(Modelo Demonstrativo)*
Modelo/template responsivo de landing page desenvolvido para apresentação comercial a potenciais clientes (projeto demonstrativo, sem clientes atendidos).
- **Demo ao vivo:** [sidneylcarneiro.github.io/site_estetica](https://sidneylcarneiro.github.io/site_estetica/)
- **Código-fonte:** [github.com/sidneylcarneiro/site_estetica](https://github.com/sidneylcarneiro/site_estetica)
- **Stack:** HTML5, CSS3 e JavaScript.
- **Foco:** Estruturação semântica, layout responsivo e organização visual voltada à conversão.

---

## 🧩 Engenharia Back-end & Resolução de Problemas

Implementações práticas focadas em performance, segurança, arquitetura e testes em Python:

1. **[Validação de Dados com FastAPI & Pydantic](https://github.com/sidneylcarneiro/exercicio-validacao)**
   - **Problema:** Entrada de dados inconsistentes na API (valores inválidos e formatos incorretos).
   - **Solução:** Camadas de validação estrita com Pydantic Fields e tipos especializados.
   - **Garantia:** Cobertura de testes unitários automatizados com Pytest.

2. **[Otimização de Queries — N+1 Problem](https://github.com/sidneylcarneiro/exercicio-n-plus-one)**
   - **Problema:** Gargalo de latência causado por múltiplas consultas ao banco dentro de loops.
   - **Solução:** *Eager Loading* com `joinedload` do SQLAlchemy, reduzindo 51 queries para apenas 1.
   - **Garantia:** Auditoria via logs do Engine SQL validando a redução de chamadas.

3. **[Semântica HTTP e Status Codes](https://github.com/sidneylcarneiro/exercicio-http-semantics)**
   - **Problema:** Endpoints retornando `200 OK` indistintamente, inclusive para recursos inexistentes.
   - **Solução:** Tratamento explícito com `HTTPException` e códigos semânticos (`201`, `204`, `404`).
   - **Garantia:** Validação de contratos via Swagger UI e monitoramento de requisições.

4. **[Variáveis de Ambiente e Segurança](https://github.com/sidneylcarneiro/exercicio-env-variables)**
   - **Problema:** Credenciais e parâmetros sensíveis expostos no código-fonte.
   - **Solução:** Isolamento de configurações com `pydantic-settings` e arquivos `.env`.
   - **Garantia:** Políticas estritas de `.gitignore` verificadas via CLI.

5. **[Modularização e Arquitetura com APIRouter](https://github.com/sidneylcarneiro/exercicio-apirouter)**
   - **Problema:** Arquivos `main.py` monolíticos dificultando evolução e leitura da API.
   - **Solução:** Separação de responsabilidades por domínios de negócio com `APIRouter`.
   - **Garantia:** Documentação OpenAPI organizada por tags e manutenção desacoplada.

6. **[Injeção de Dependências e Ciclo de Vida de Conexão](https://github.com/sidneylcarneiro/exercicio-injecao-dependencia)**
   - **Problema:** Vazamento de conexões (*memory leaks*) em falhas e exceções não tratadas.
   - **Solução:** Gerenciamento de sessão via `Depends` e geradores (`yield` / `finally`).
   - **Garantia:** Encerramento determinístico de sessões comprovado em logs de execução.

7. **[Processamento Assíncrono com Background Tasks](https://github.com/sidneylcarneiro/exercicio-background-tasks)**
   - **Problema:** Rotinas pesadas bloqueando a resposta síncrona da API.
   - **Solução:** Delegação de tarefas em segundo plano utilizando `BackgroundTasks`.
   - **Garantia:** Redução do tempo de resposta da requisição de segundos para milissegundos.

8. **[Desenvolvimento Orientado a Testes (TDD)](https://github.com/sidneylcarneiro/tdd)**
   - **Foco:** Ciclo *Red-Green-Refactor* aplicado à construção de regras de negócio confiáveis em Python.

---

## 📫 Contato

- **LinkedIn:** [linkedin.com/in/sidneylcarneiro](https://www.linkedin.com/in/sidneylcarneiro/)
- **Atuação:** Remoto ou Rio de Janeiro - RJ
