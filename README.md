# **DOCUMENTAÇÃO DE TESTES - SISTEMA DE GESTÃO ACADÊMICA**

---

## **ÍNDICE**

1. [Testes Funcionais](#1-testes-funcionais)
2. [Testes de Interface/Usabilidade](#2-testes-de-interfaceusabilidade)
3. [Testes Unitários](#3-testes-unitários)
4. [Testes Automatizados (End-to-End)](#4-testes-automatizados-end-to-end)
5. [Testes de Validação e Tratamento de Erros](#5-testes-de-validação-e-tratamento-de-erros)
6. [Ferramentas Utilizadas](#6-ferramentas-utilizadas)

---

## **1. TESTES FUNCIONAIS**

### **Objetivo**
Validar se o sistema executa corretamente as funcionalidades principais conforme os requisitos especificados.

### **1.1 Mural de Avisos**

| **CT-001** | **Publicação de Aviso pelo Administrador** |
|------------|---------------------------------------------|
| **Objetivo** | Verificar se o administrador consegue publicar novos avisos no mural |
| **Pré-condições** | - Administrador logado no sistema<br>- Acesso à página de mural administrativo |
| **Passos** | 1. Acessar "Mural Administrativo"<br>2. Clicar em "Adicionar Novo Aviso"<br>3. Preencher campo "Conteúdo" com texto válido<br>4. Clicar em "Publicar" |
| **Resultado Esperado** | - Aviso é publicado com sucesso<br>- Mensagem de confirmação exibida<br>- Aviso aparece no topo da lista |

| **CT-002** | **Edição de Aviso** |
|------------|---------------------|
| **Objetivo** | Verificar se o administrador consegue editar avisos existentes |
| **Pré-condições** | - Administrador logado<br>- Pelo menos um aviso publicado |
| **Passos** | 1. Localizar aviso na lista<br>2. Clicar em "Editar"<br>3. Modificar o conteúdo<br>4. Salvar alterações |
| **Resultado Esperado** | - Aviso é atualizado com o novo conteúdo<br>- Data de modificação é registrada |

| **CT-003** | **Exclusão de Aviso** |
|------------|----------------------|
| **Objetivo** | Verificar se o administrador consegue excluir avisos |
| **Pré-condições** | - Administrador logado<br>- Pelo menos um aviso publicado |
| **Passos** | 1. Localizar aviso na lista<br>2. Clicar em "Excluir"<br>3. Confirmar exclusão |
| **Resultado Esperado** | - Aviso é removido da lista<br>- Confirmação de exclusão exibida |

| **CT-004** | **Visualização de Avisos por Usuários** |
|------------|------------------------------------------|
| **Objetivo** | Verificar se usuários comuns conseguem visualizar os avisos |
| **Pré-condições** | - Usuário logado no sistema<br>- Avisos publicados pelo administrador |
| **Passos** | 1. Acessar "Mural de Avisos"<br>2. Visualizar lista de avisos |
| **Resultado Esperado** | - Todos os avisos são exibidos<br>- Informações de data e conteúdo corretas |

### **1.2 Sistema de Chat**

| **CT-005** | **Envio de Mensagens Individuais** |
|------------|-------------------------------------|
| **Objetivo** | Verificar se usuários conseguem enviar mensagens individuais |
| **Pré-condições** | - Dois usuários cadastrados e logados<br>- Acesso à funcionalidade de chat |
| **Passos** | 1. Usuário A acessa "Conversas"<br>2. Seleciona conversa com Usuário B<br>3. Digita mensagem no campo de texto<br>4. Pressiona "Enviar" |
| **Resultado Esperado** | - Mensagem é enviada com sucesso<br>- Data/hora registradas corretamente<br>- Remetente identificado corretamente |

| **CT-006** | **Recebimento de Mensagens em Tempo Real** |
|------------|---------------------------------------------|
| **Objetivo** | Verificar se mensagens são recebidas em tempo real |
| **Pré-condições** | - Dois usuários em conversas ativas |
| **Passos** | 1. Usuário A envia mensagem para Usuário B<br>2. Verificar se aparece na tela do Usuário B |
| **Resultado Esperado** | - Mensagem aparece imediatamente na conversa<br>- Notificação de nova mensagem |

| **CT-007** | **Histórico de Conversas** |
|------------|----------------------------|
| **Objetivo** | Verificar se o histórico de mensagens é mantido |
| **Pré-condições** | - Conversa com mensagens anteriores |
| **Passos** | 1. Acessar conversa existente<br>2. Verificar mensagens anteriores |
| **Resultado Esperado** | - Todas as mensagens anteriores são exibidas<br>- Ordem cronológica correta |

### **1.3 Calendário de Eventos**

| **CT-008** | **Criação de Evento (Administrador)** |
|------------|----------------------------------------|
| **Objetivo** | Verificar se administrador consegue criar eventos |
| **Pré-condições** | - Administrador logado<br>- Acesso ao calendário administrativo |
| **Passos** | 1. Acessar "Calendário Administrativo"<br>2. Clicar em "Novo Evento"<br>3. Preencher título, descrição e data<br>4. Selecionar turma/curso<br>5. Salvar evento |
| **Resultado Esperado** | - Evento é criado com sucesso<br>- Aparece no calendário na data correta |

| **CT-009** | **Visualização de Eventos por Turma** |
|------------|---------------------------------------|
| **Objetivo** | Verificar se alunos veem apenas eventos de sua turma |
| **Pré-condições** | - Aluno cadastrado em turma específica<br>- Eventos criados para diferentes turmas |
| **Passos** | 1. Aluno acessa "Calendário"<br>2. Visualizar eventos exibidos |
| **Resultado Esperado** | - Apenas eventos da turma do aluno são exibidos<br>- Informações completas do evento |

### **1.4 Perfil do Usuário**

| **CT-010** | **Visualização de Dados Pessoais** |
|------------|-------------------------------------|
| **Objetivo** | Verificar se usuário consegue visualizar seus dados |
| **Pré-condições** | - Usuário logado no sistema |
| **Passos** | 1. Acessar "Perfil"<br>2. Verificar informações exibidas |
| **Resultado Esperado** | - Nome, CPF, curso exibidos corretamente<br>- Informações acadêmicas atualizadas |

| **CT-011** | **Upload de Atestado** |
|------------|------------------------|
| **Objetivo** | Verificar funcionalidade de upload de documentos |
| **Pré-condições** | - Usuário logado<br>- Arquivo de atestado válido |
| **Passos** | 1. Acessar "Perfil"<br>2. Clicar em "Enviar Atestado"<br>3. Selecionar arquivo (PDF/JPG)<br>4. Fazer upload |
| **Resultado Esperado** | - Arquivo é enviado com sucesso<br>- Confirmação de recebimento<br>- Arquivo vinculado ao perfil do aluno |

### **1.5 Cadastro de Aluno (Administrador)**

| **CT-012** | **Cadastro de Novo Aluno** |
|------------|----------------------------|
| **Objetivo** | Verificar se administrador consegue cadastrar novos alunos |
| **Pré-condições** | - Administrador logado<br>- Dados válidos do aluno |
| **Passos** | 1. Acessar "Cadastro de Alunos"<br>2. Preencher nome, CPF, senha<br>3. Selecionar curso<br>4. Confirmar cadastro |
| **Resultado Esperado** | - Aluno cadastrado com sucesso<br>- Dados salvos no banco de dados<br>- Possibilidade de login imediato |

| **CT-013** | **Validação de CPF Duplicado** |
|------------|--------------------------------|
| **Objetivo** | Verificar se sistema impede cadastro com CPF já existente |
| **Pré-condições** | - Administrador logado<br>- Aluno já cadastrado com CPF específico |
| **Passos** | 1. Tentar cadastrar novo aluno com CPF já existente |
| **Resultado Esperado** | - Sistema bloqueia cadastro<br>- Mensagem de erro informativa |

### **1.6 AAPM (Associação de Alunos e Pais de Mestres)**

| **CT-014** | **Visualização de Alunos Assinantes** |
|------------|---------------------------------------|
| **Objetivo** | Verificar se AAPM consegue visualizar dados dos assinantes |
| **Pré-condições** | - Acesso administrativo AAPM<br>- Alunos cadastrados como assinantes |
| **Passos** | 1. Acessar "Painel AAPM"<br>2. Visualizar lista de assinantes |
| **Resultado Esperado** | - Lista completa de alunos assinantes<br>- Dados pessoais e acadêmicos atualizados |

---

## **2. TESTES DE INTERFACE/USABILIDADE**

### **Objetivo**
Validar se a interface do usuário está funcionando corretamente e oferece boa experiência de uso.

### **2.1 Testes de Renderização de Página**

| **CT-015** | **Carregamento da Tela de Login** |
|------------|-----------------------------------|
| **Objetivo** | Verificar se página de login carrega corretamente |
| **Passos** | 1. Acessar URL da aplicação<br>2. Verificar elementos da tela |
| **Resultado Esperado** | - Campo CPF com máscara formatada<br>- Campo senha do tipo password<br>- Botão "Entrar" visível e funcional |

| **CT-016** | **Renderização do Mural de Avisos** |
|------------|-------------------------------------|
| **Objetivo** | Verificar se mural exibe informações corretamente |
| **Passos** | 1. Usuário logado acessa mural<br>2. Verificar layout e dados |
| **Resultado Esperado** | - Avisos listados em ordem cronológica<br>- Data e conteúdo visíveis<br>- Layout responsivo |

| **CT-017** | **Interface do Chat** |
|------------|----------------------|
| **Objetivo** | Verificar se interface de chat está funcional |
| **Passos** | 1. Acessar conversas<br>2. Abrir chat específico |
| **Resultado Esperado** | - Mensagens anteriores carregadas<br>- Campo de texto funcional<br>- Botão enviar responsivo |

| **CT-018** | **Visualização do Calendário** |
|------------|-------------------------------|
| **Objetivo** | Verificar se calendário exibe eventos corretamente |
| **Passos** | 1. Acessar página de calendário<br>2. Verificar eventos nas datas |
| **Resultado Esperado** | - Eventos aparecem nas datas corretas<br>- Informações completas visíveis<br>- Navegação entre meses funcional |

### **2.2 Testes de Formulários**

| **CT-019** | **Validação de Campos Obrigatórios** |
|------------|---------------------------------------|
| **Objetivo** | Verificar se campos obrigatórios são validados |
| **Passos** | 1. Tentar submeter formulário com campos vazios |
| **Resultado Esperado** | - Mensagens de erro específicas<br>- Campos destacados em vermelho<br>- Foco no primeiro campo com erro |

| **CT-020** | **Formatação de CPF** |
|------------|----------------------|
| **Objetivo** | Verificar se máscara de CPF funciona corretamente |
| **Passos** | 1. Digitar números no campo CPF<br>2. Verificar formatação automática |
| **Resultado Esperado** | - Formato XXX.XXX.XXX-XX aplicado<br>- Limitação de 11 dígitos<br>- Apenas números aceitos |

| **CT-021** | **Upload de Arquivos** |
|------------|------------------------|
| **Objetivo** | Verificar se upload aceita apenas formatos válidos |
| **Passos** | 1. Tentar fazer upload de diferentes tipos de arquivo |
| **Resultado Esperado** | - PDF e JPG aceitos<br>- Outros formatos rejeitados<br>- Mensagem de erro clara |

---

## **3. TESTES UNITÁRIOS**

### **Objetivo**
Testar funções específicas do código isoladamente, sem dependências externas.

### **3.1 Funções de Autenticação**

| **Função** | **login(cpf, password)** |
|------------|--------------------------|
| **Teste** | **TU-001: Login com credenciais válidas** |
| **Entrada** | CPF: "12345678901", Senha: "senha123" |
| **Resultado Esperado** | Token JWT válido retornado |

| **Função** | **login(cpf, password)** |
|------------|--------------------------|
| **Teste** | **TU-002: Login com CPF inválido** |
| **Entrada** | CPF: "00000000000", Senha: "senha123" |
| **Resultado Esperado** | Erro "Usuário não encontrado" |

| **Função** | **login(cpf, password)** |
|------------|--------------------------|
| **Teste** | **TU-003: Login com senha incorreta** |
| **Entrada** | CPF: "12345678901", Senha: "senhaErrada" |
| **Resultado Esperado** | Erro "Senha incorreta" |

### **3.2 Funções de Mensagens**

| **Função** | **enviarMensagem(remetenteId, conversaId, conteudo)** |
|------------|------------------------------------------------------|
| **Teste** | **TU-004: Envio de mensagem válida** |
| **Entrada** | remetenteId: 1, conversaId: 1, conteudo: "Olá!" |
| **Resultado Esperado** | Mensagem salva com ID, data/hora e status "não lida" |

| **Função** | **enviarMensagem(remetenteId, conversaId, conteudo)** |
|------------|------------------------------------------------------|
| **Teste** | **TU-005: Tentativa de enviar mensagem vazia** |
| **Entrada** | remetenteId: 1, conversaId: 1, conteudo: "" |
| **Resultado Esperado** | Erro "Conteúdo não pode estar vazio" |

### **3.3 Funções do Calendário**

| **Função** | **criarEvento(titulo, descricao, data, cursoId)** |
|------------|---------------------------------------------------|
| **Teste** | **TU-006: Criação de evento válido** |
| **Entrada** | titulo: "Prova", descricao: "Prova de matemática", data: "2024-12-15", cursoId: 1 |
| **Resultado Esperado** | Evento salvo com ID único e dados corretos |

| **Função** | **filtrarEventosPorCurso(cursoId)** |
|------------|-------------------------------------|
| **Teste** | **TU-007: Filtrar eventos por curso** |
| **Entrada** | cursoId: 1 |
| **Resultado Esperado** | Retorna apenas eventos do curso especificado |

### **3.4 Funções de Validação**

| **Função** | **validarCPF(cpf)** |
|------------|---------------------|
| **Teste** | **TU-008: CPF válido** |
| **Entrada** | "12345678901" |
| **Resultado Esperado** | true |

| **Função** | **validarCPF(cpf)** |
|------------|---------------------|
| **Teste** | **TU-009: CPF inválido** |
| **Entrada** | "12345" |
| **Resultado Esperado** | false |

| **Função** | **validarUpload(arquivo)** |
|------------|----------------------------|
| **Teste** | **TU-010: Arquivo PDF válido** |
| **Entrada** | arquivo.type: "application/pdf", tamanho: 2MB |
| **Resultado Esperado** | true |

| **Função** | **validarUpload(arquivo)** |
|------------|----------------------------|
| **Teste** | **TU-011: Arquivo com formato inválido** |
| **Entrada** | arquivo.type: "text/plain" |
| **Resultado Esperado** | false |

---

## **4. TESTES AUTOMATIZADOS (END-TO-END)**

### **Objetivo**
Simular fluxos completos de usuário de forma automatizada, testando a integração entre frontend e backend.

### **4.1 Fluxo de Login e Navegação**

| **TA-001** | **Fluxo Completo de Login** |
|------------|------------------------------|
| **Objetivo** | Testar login e redirecionamento |
| **Passos Automatizados** | 1. Acessar página de login<br>2. Preencher CPF: "12345678901"<br>3. Preencher senha: "senha123"<br>4. Clicar em "Entrar"<br>5. Verificar redirecionamento para dashboard |
| **Validações** | - Login realizado com sucesso<br>- URL alterada para dashboard<br>- Nome do usuário aparece no header |

### **4.2 Fluxo de Publicação no Mural**

| **TA-002** | **Publicar e Visualizar Aviso** |
|------------|----------------------------------|
| **Objetivo** | Testar publicação de aviso pelo admin e visualização por usuário comum |
| **Passos Automatizados** | 1. Login como administrador<br>2. Acessar mural administrativo<br>3. Publicar novo aviso<br>4. Logout<br>5. Login como usuário comum<br>6. Verificar se aviso aparece no mural |
| **Validações** | - Aviso publicado com sucesso<br>- Aviso visível para usuários comuns<br>- Data e conteúdo corretos |

### **4.3 Fluxo de Chat**

| **TA-003** | **Envio e Recebimento de Mensagem** |
|------------|--------------------------------------|
| **Objetivo** | Testar comunicação entre dois usuários |
| **Passos Automatizados** | 1. Login usuário A<br>2. Abrir chat com usuário B<br>3. Enviar mensagem "Olá!"<br>4. Logout usuário A<br>5. Login usuário B<br>6. Verificar mensagem recebida |
| **Validações** | - Mensagem enviada com sucesso<br>- Mensagem aparece na conversa do destinatário<br>- Data/hora corretas |

### **4.4 Fluxo de Criação de Evento**

| **TA-004** | **Criar Evento e Verificar Visualização** |
|------------|---------------------------------------------|
| **Objetivo** | Testar criação de evento e visualização por aluno da turma |
| **Passos Automatizados** | 1. Login como administrador<br>2. Criar evento para turma específica<br>3. Logout<br>4. Login como aluno da turma<br>5. Verificar evento no calendário |
| **Validações** | - Evento criado com sucesso<br>- Evento aparece no calendário do aluno<br>- Dados do evento corretos |

### **4.5 Fluxo de Upload de Atestado**

| **TA-005** | **Upload e Armazenamento de Documento** |
|------------|------------------------------------------|
| **Objetivo** | Testar upload de arquivo pelo usuário |
| **Passos Automatizados** | 1. Login como usuário<br>2. Acessar perfil<br>3. Fazer upload de atestado PDF<br>4. Verificar confirmação<br>5. Verificar se arquivo foi armazenado |
| **Validações** | - Upload realizado com sucesso<br>- Arquivo armazenado corretamente<br>- Vínculo com perfil do usuário |

---

## **5. TESTES DE VALIDAÇÃO E TRATAMENTO DE ERROS**

### **Objetivo**
Verificar se o sistema trata adequadamente situações de erro e campos inválidos.

### **5.1 Validação de Login**

| **TV-001** | **Login com campos vazios** |
|------------|------------------------------|
| **Situação** | Tentativa de login sem preencher CPF e senha |
| **Resultado Esperado** | - Mensagem "Preencha todos os campos obrigatórios"<br>- Campos destacados em vermelho<br>- Login não realizado |

| **TV-002** | **CPF com formato inválido** |
|------------|-------------------------------|
| **Situação** | Inserir CPF com menos de 11 dígitos |
| **Resultado Esperado** | - Mensagem "CPF deve conter 11 dígitos"<br>- Campo CPF em foco<br>- Botão entrar desabilitado |

### **5.2 Validação de Cadastro**

| **TV-003** | **Cadastro sem preencher nome** |
|------------|----------------------------------|
| **Situação** | Tentativa de cadastrar aluno sem nome |
| **Resultado Esperado** | - Erro "Nome é obrigatório"<br>- Campo nome destacado<br>- Cadastro não realizado |

| **TV-004** | **CPF duplicado no cadastro** |
|------------|-------------------------------|
| **Situação** | Cadastrar aluno com CPF já existente |
| **Resultado Esperado** | - Erro "CPF já cadastrado no sistema"<br>- Sugestão para verificar dados<br>- Cadastro bloqueado |

### **5.3 Validação de Mensagens**

| **TV-005** | **Envio de mensagem vazia** |
|------------|------------------------------|
| **Situação** | Tentar enviar mensagem sem conteúdo |
| **Resultado Esperado** | - Botão "Enviar" permanece desabilitado<br>- Mensagem não é enviada<br>- Campo de texto em foco |

### **5.4 Validação de Eventos**

| **TV-006** | **Criar evento sem data** |
|------------|---------------------------|
| **Situação** | Tentar criar evento sem preencher data |
| **Resultado Esperado** | - Erro "Data é obrigatória"<br>- Campo data destacado<br>- Evento não criado |

| **TV-007** | **Data de evento no passado** |
|------------|-------------------------------|
| **Situação** | Criar evento com data anterior à atual |
| **Resultado Esperado** | - Aviso "Data deve ser futura"<br>- Opção de confirmar mesmo assim<br>- Validação de permissão |

### **5.5 Validação de Upload**

| **TV-008** | **Upload de arquivo muito grande** |
|------------|-------------------------------------|
| **Situação** | Tentar fazer upload de arquivo > 5MB |
| **Resultado Esperado** | - Erro "Arquivo muito grande (máx. 5MB)"<br>- Upload cancelado<br>- Sugestão de compressão |

| **TV-009** | **Formato de arquivo inválido** |
|------------|----------------------------------|
| **Situação** | Upload de arquivo .txt ou .exe |
| **Resultado Esperado** | - Erro "Apenas PDF e JPG são aceitos"<br>- Lista de formatos válidos<br>- Upload bloqueado |

### **5.6 Validação de Conexão**

| **TV-010** | **Perda de conexão durante operação** |
|------------|----------------------------------------|
| **Situação** | Conexão com internet perdida durante envio |
| **Resultado Esperado** | - Mensagem "Falha na conexão"<br>- Botão "Tentar novamente"<br>- Dados preservados no formulário |

---

## **6. FERRAMENTAS UTILIZADAS**

### **6.1 Desenvolvimento**
- **Frontend:** Next.js 15.5.2 com React 19.1.0 e TypeScript
- **Backend:** Node.js com Express e TypeScript
- **Banco de Dados:** PostgreSQL com Prisma ORM
- **Real-time:** Socket.io para chat e Supabase para atualizações em tempo real

### **6.2 Testes Recomendados**

#### **Testes Unitários**
- **Jest:** Para testes de funções JavaScript/TypeScript
- **React Testing Library:** Para componentes React
- **Supertest:** Para testes de API REST

#### **Testes End-to-End**
- **Cypress:** Automação de interface web
- **Playwright:** Alternativa moderna ao Selenium
- **Puppeteer:** Para testes com Chrome headless

#### **Testes de Performance**
- **Lighthouse:** Auditoria de performance web
- **Artillery:** Testes de carga
- **K6:** Testes de stress

#### **Testes de Acessibilidade**
- **Axe-core:** Validação de acessibilidade
- **Pa11y:** Testes automatizados de acessibilidade

### **6.3 Estrutura de Testes Sugerida**

```
tests/
├── unit/
│   ├── auth.test.js
│   ├── messages.test.js
│   ├── calendar.test.js
│   └── validation.test.js
├── integration/
│   ├── api/
│   │   ├── mural.test.js
│   │   ├── chat.test.js
│   │   └── users.test.js
│   └── components/
│       ├── Login.test.tsx
│       ├── MuralAdm.test.tsx
│       └── Calendar.test.tsx
├── e2e/
│   ├── login-flow.spec.js
│   ├── mural-flow.spec.js
│   ├── chat-flow.spec.js
│   └── calendar-flow.spec.js
└── fixtures/
    ├── users.json
    ├── messages.json
    └── events.json
```

### **6.4 Métricas de Cobertura de Testes**

| **Categoria** | **Meta de Cobertura** | **Justificativa** |
|---------------|----------------------|-------------------|
| Funções Críticas (Login, Cadastro) | 95% | Alta importância para segurança |
| API Endpoints | 90% | Garantir integridade dos dados |
| Componentes UI | 80% | Experiência do usuário |
| Validações | 100% | Prevenir dados inválidos |
| Fluxos E2E | 70% | Cobertura dos cenários principais |

---

## **7. CRONOGRAMA DE EXECUÇÃO DE TESTES**

### **Fase 1: Testes Unitários (Semana 1)**
- Implementar testes para funções de autenticação
- Testar validações de dados
- Verificar funções de manipulação de mensagens

### **Fase 2: Testes de Integração (Semana 2)**  
- Testar APIs do backend
- Validar componentes React
- Verificar integração com banco de dados

### **Fase 3: Testes End-to-End (Semana 3)**
- Implementar testes de fluxos principais
- Automatizar cenários de usuário
- Validar funcionalidades críticas

### **Fase 4: Testes de Validação (Semana 4)**
- Testar tratamento de erros
- Validar campos obrigatórios
- Verificar segurança e limites

---

## **8. CONCLUSÃO**

Este plano de testes abrange todas as funcionalidades principais do sistema de gestão acadêmica, garantindo que:

✅ **Funcionalidades** estão implementadas corretamente
✅ **Interface** oferece boa experiência ao usuário  
✅ **Código** funciona isoladamente
✅ **Fluxos** funcionam de ponta a ponta
✅ **Erros** são tratados adequadamente

A execução destes testes garante a **qualidade**, **confiabilidade** e **usabilidade** do sistema, demonstrando o cumprimento dos requisitos especificados e a robustez da solução desenvolvida.

---

**Documento elaborado para fins acadêmicos - TCC**  
**Data:** Outubro/2024  
**Versão:** 1.0
