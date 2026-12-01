+++
Talk_date = ""
Talk_start_time = ""
Talk_end_time = ""
Title = "Engenharia do Caos e Escalabilidade na AWS: Uma abordagem pedagógica"
Type = "talk"
Speakers = ["rafael-levi-batista-costa"]
+++

Existe uma lacuna crítica na formação de novos profissionais de tecnologia: a enorme dificuldade de conectar os conceitos fundamentais de Sistemas Distribuídos — ensinados na graduação através de literaturas clássicas como a de Andrew S. Tanenbaum — com a realidade e a complexidade do mercado atual. Os alunos aprendem, em teoria, sobre tolerância a falhas e comunicação entre processos, mas lutam para entender como isso fundamenta tecnologias de abstração massiva, como AWS, Kubernetes e pipelines de CI/CD. O problema é como tangibilizar essa teoria para o dia a dia de um Engenheiro de Confiabilidade (SRE) ou Cloud Architect.

**A Abordagem (Como resolvemos):**

Para preencher essa lacuna, utilizamos a metodologia Problem-Based Learning (PBL) com uma abordagem extrema de "Mão na Massa". A palestra utiliza a nuvem pública (AWS) não apenas como ferramenta, mas como um "laboratório de física" ao vivo. Simulamos o cenário de uma equipe de Cloud/SRE que precisa garantir 100% de uptime para o sistema de vendas de um grande evento sob tráfego massivo. Em vez de apenas diagramas, mostramos a arquitetura baseada em instâncias EC2 Multi-AZ, Application Load Balancer (ALB) com Health Checks rigorosos e roteamento global com Route 53.

**Os Key Takeaways (Resultados Reais):**

A culminação da apresentação é o "Teste de Fogo". Com um teste de carga gerando requisições simultâneas reais via Postman, atuaremos como um "Agente do Caos", desligando servidores fisicamente no console da AWS sem aviso prévio. A audiência verá o que realmente significa "Transparência de Falha" na prática: o Load Balancer percebe a queda instantaneamente, isola a EC2 morta e redireciona o tráfego pesado para as zonas saudáveis em questão de segundos, mantendo a taxa de sucesso em 100% sem que o usuário final perceba.
