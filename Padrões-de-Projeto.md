# **PROXY**
O padrão Proxy é uma forma de gerenciar a entrada e saída de dados, para que sejam controlados. Em palavras mais simples, o Proxy pode ser usado para verificar se as informações fornecidas por um usuário estão corretas antes de inserir mais uma despesa. Por exemplo, se o usuário tentar adicionar uma nova despesa que não comporta o saldo dele, a ação é bloqueada.

# **OBSERVER**
O padrão Observer está sendo usado para acompanhar quanto o usuário está gastando e avisar quando estiver chegando perto de um limite (80% do salario). Por exemplo, um Observer pode acompanhar quanto dinheiro um usuário tem e dizer quando ele já gastou 80% do seu salário.

# **STRATEGY**
O padrão Strategy nos ajuda a calcular a quantidade ideal ou ótima de dinheiro que devemos economizar, levando em consideração critérios específicos. Imagine que você está tentando controlar suas despesas pessoais e quer economizar dinheiro. O Strategy pode te ajudar a calcular a quantidade ideal de economia com base em diferentes critérios, como um percentual da sua renda ou metas financeiras específicas que você tenha.
Quando o usuário for ser criado, será requisitado se ele quer economizar uma quantia ideal (20% do salário) ou ótima (30% do salário) e será informado a quantia exata posteriormente para ele.

# **BUILDER**
O padrão Builder nos ajudará a construir objetos de maneira flexível e personalizada. O Builder nos permite criar diferentes tipos de usuários, cada um com suas próprias informações, como nome, salário e estratégia de economia.

# **SINGLETON**
O padrão Singleton garante que haverá apenas uma instância da classe usuário em todo o programa. É como se você tivesse apenas uma chave para acessar o usuário.
Portanto, o Singleton é uma forma de garantir a consistência dos dados e evitar a criação de múltiplas instâncias desnecessárias no nosso programa.