# **Princípio Aberto/Fechado (Open/Closed Principle)**
Este princípio afirma que as entidades de software – classes, módulos, funções, entre outros – devem ser abertas para extensão e fechadas para modificação. Na perspectiva do nosso software, esse princípio é seguido ao utilizar o padrão Strategy. Por exemplo, as duas estratégias para calcular valores de economia ideais podem ser estendidas incluindo novas classes para estratégias sem fazer modificações nas atuais classes.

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


# **Princípio da Responsabilidade Única (Single Responsibility Principle)**
Esse princípio afirma que uma classe deve ter apenas uma razão para mudar, ou seja, uma única responsabilidade. Quando considerado no contexto de software, isso significa que cada classe deve fazer apenas uma tarefa ou funcionalidade. Dessa forma, a classe Usuario armazena informações sobre o usuário, bem como métodos para trabalhar com ele – adicionar gastos ou verificar dinheiro restante. Assim, é garantido que haja apenas uma responsabilidade e a classe não seja tornada muito complexa ou difícil de manter.

import java.util.ArrayList;
import java.util.List;

public class Usuario implements Observable {
    private String nome;
    private double salario;
    private double saldo;
    private List<Despesa> despesas;
    private List<Observer> observers;
    private EstrategiaEconomia estrategiaEconomia;

    public Usuario(String nome, double salario, EstrategiaEconomia estrategiaEconomia) {
        this.nome = nome;
        this.salario = salario;
        this.saldo = salario;
        this.despesas = new ArrayList<>();
        this.observers = new ArrayList<>();
        this.estrategiaEconomia = estrategiaEconomia;
        System.out.println("Usuário(a) "+nome+" criado(a) com sucesso!\nSeu salário é de R$"+salario+"\nSegundo a estrategia escolhida, no fim do mês ele(a) deverá guardar: R$"+estrategiaEconomia.calcularValorIdeal(salario)+"\n");
    }

    public void adicionarGasto(Despesa despesa) {
        this.despesas.add(despesa);
        this.saldo -= despesa.getValor();
        System.out.println("Despesa adicionada: " + despesa.getDescricao() + " - Valor: " + despesa.getValor());
      notifyObservers();
    }

    public void adicionarSaldo(double valor) {
        this.saldo += valor;
    }
}


# **Princípio da Inversão de Dependências (Dependency Inversion Principle)**
Este princípio expressa que as classes de alto nível não devem depender de classes de baixo nível, mas sim ambas devem depender das abstrações. O Dependency Injection é uma técnica comum usada no desenvolvimento de software para seguir o princípio de inversão de dependência . Por exemplo, no padrão Strategy mencionado, através do qual os valores de economia ótima e ideal são calculados, as classes de alto nível dependem da interface EstrategiaEconomia , em vez das concretas classes de estratégia . Isso permite que as diferentes estratégias sejam substituídas sem alterar o código que as utiliza. Portanto, o software é mais fácil de modificar e manter.

public interface EstrategiaEconomia {
    double calcularValorIdeal(double salario);
}
