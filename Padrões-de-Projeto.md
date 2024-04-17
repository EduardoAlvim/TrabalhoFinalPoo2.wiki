# **PROXY**
O padrão Proxy é uma forma de gerenciar a entrada e saída de dados, para que sejam controlados. Em palavras mais simples, o Proxy pode ser usado para verificar se as informações fornecidas por um usuário estão corretas antes de inserir mais uma despesa. Por exemplo, se o usuário tentar adicionar uma nova despesa que não comporta o saldo dele, a ação é bloqueada.

public class UsuarioProxy {
    private Usuario usuario;

    public UsuarioProxy(Usuario usuario) {
        this.usuario = usuario;
    }

    public void adicionarGasto(Despesa despesa) {
        if (despesa.getValor() <= usuario.getSaldo()) {
            usuario.adicionarGasto(despesa);
        } else {
            System.out.println("Erro: Saldo insuficiente para adicionar gasto.");
        }
    }

    public void adicionarSaldo(double valor) {
        usuario.adicionarSaldo(valor);
    }

    public double getSaldo() {
        return usuario.getSaldo();
    }
}

# **OBSERVER**
O padrão Observer está sendo usado para acompanhar quanto o usuário está gastando e avisar quando estiver chegando perto de um limite (80% do salario). Por exemplo, um Observer pode acompanhar quanto dinheiro um usuário tem e dizer quando ele já gastou 80% do seu salário.

public class UsuarioObserver implements Observer {
    private Usuario usuario;
    private double limiteGastos;

    public UsuarioObserver(Usuario usuario) {
        this.usuario = usuario;
        this.usuario.addObserver(this);
        this.limiteGastos = 0.8;
    }

    @Override
    public void update() {
      double limitePermitido = usuario.getSalario() - (usuario.getSalario() * limiteGastos);
      
      if (usuario.getSaldo() <= limitePermitido) {
          System.out.println("Aviso: Você gastou 80% do seu salário. Considere revisar suas despesas.");
      }
    }
}

# **STRATEGY**
O padrão Strategy nos ajuda a calcular a quantidade ideal ou ótima de dinheiro que devemos economizar, levando em consideração critérios específicos. Imagine que você está tentando controlar suas despesas pessoais e quer economizar dinheiro. O Strategy pode te ajudar a calcular a quantidade ideal de economia com base em diferentes critérios, como um percentual da sua renda ou metas financeiras específicas que você tenha.
Quando o usuário for ser criado, será requisitado se ele quer economizar uma quantia ideal (20% do salário) ou ótima (30% do salário) e será informado a quantia exata posteriormente para ele.

public interface EstrategiaEconomia {
    double calcularValorIdeal(double salario);
}

public class EstrategiaIdeal implements EstrategiaEconomia {
    @Override
    public double calcularValorIdeal(double salario) {
        return salario * 0.20; // 20% do salário
    }
}

public class EstrategiaOtimo implements EstrategiaEconomia {
    @Override
    public double calcularValorIdeal(double salario) {
        return salario * 0.30; // 30% do salário
    }
}

# **BUILDER**
O padrão Builder nos ajudará a construir objetos de maneira flexível e personalizada. O Builder nos permite criar diferentes tipos de usuários, cada um com suas próprias informações, como nome, salário e estratégia de economia.

public class UsuarioBuilder {
  private String nome;
  private double salario;
  private EstrategiaEconomia estrategiaEconomia;

  public UsuarioBuilder setNome(String nome) {
    this.nome = nome;
    return this;
  }

  public UsuarioBuilder setSalario(double salario) {
    this.salario = salario;
    return this;
  }

  public UsuarioBuilder setEstrategiaEconomia(int estrategia) {
    if(estrategia == 2){
    this.estrategiaEconomia = new EstrategiaOtimo();}
    else{
      this.estrategiaEconomia = new EstrategiaIdeal();
    }
    return this;
  }

  public Usuario build() {
    return new Usuario(nome, salario, estrategiaEconomia);
  }
}

# **SINGLETON**
O padrão Singleton garante que haverá apenas uma instância da classe usuário em todo o programa. É como se você tivesse apenas uma chave para acessar o usuário.
Portanto, o Singleton é uma forma de garantir a consistência dos dados e evitar a criação de múltiplas instâncias desnecessárias no nosso programa.

public class UsuarioSingleton {
    private static UsuarioSingleton instancia;
    private Usuario usuario;

    private UsuarioSingleton(Usuario usuario) {
        this.usuario = usuario;
    }

    public static UsuarioSingleton getInstance(Usuario usuario) {
        if (instancia == null) {
            instancia = new UsuarioSingleton(usuario);
        }
        return instancia;
    }
}
