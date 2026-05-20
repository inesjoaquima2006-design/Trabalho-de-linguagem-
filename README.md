# Trabalho-de-linguagem-
Tarefa 
public class Livro {

    private String titulo;

    private int copiasDisponiveis;

    public Livro(String titulo, int copiasDisponiveis) {

        this.titulo = titulo;

        this.copiasDisponiveis = copiasDisponiveis;
    }

    public boolean emprestar() {

        if (copiasDisponiveis > 0) {

            copiasDisponiveis--;

            return true;
        }

        return false;
    }

    public void devolver() {

        copiasDisponiveis++;
    }

    public void mostrarCopias() {

        System.out.println(
                "Cópias disponíveis: "
                        + copiasDisponiveis
        );
    }
} java;

import java.util.ArrayList;
import java.util.List;

public class Aluno {

    private List<Livro> emprestimos = new ArrayList<>();

    private final int LIMITE = 3;

    public boolean matricularLivro(Livro livro) {

        if (emprestimos.size() >= LIMITE) {

            System.out.println("Limite de empréstimos atingido.");

            return false;
        }

        emprestimos.add(livro);

        return true;
    }
}

import java.util.ArrayList;
import java.util.List;

public class Biblioteca {

    private List<Livro> catalogo = new ArrayList<>();

    public void adicionarLivro(Livro livro) {

        catalogo.add(livro);
    }

    public void buscarPorTitulo(String titulo) {

        for (Livro l : catalogo) {

            if (l.getTitulo().equalsIgnoreCase(titulo)) {

                System.out.println(l.info());
            }
        }
    }

    public void buscarPorAutor(String autor) {

        for (Livro l : catalogo) {

            if (l.getAutor().equalsIgnoreCase(autor)) {

                System.out.println(l.info());
            }
        }
    }

    public void buscarPorIsbn(String isbn) {

        for (Livro l : catalogo) {

            if (l.getIsbn().equals(isbn)) {

                System.out.println(l.info());
            }
        }
    }
}

import java.io.FileOutputStream;
import java.io.ObjectOutputStream;

public class SalvarDados {

    public static void main(String[] args) {

        try {

            FileOutputStream arquivo =
                    new FileOutputStream("livros.dat");

            ObjectOutputStream objeto =
                    new ObjectOutputStream(arquivo);

            objeto.writeObject("Dados da biblioteca");

            objeto.close();

            System.out.println("Dados salvos.");

        } catch (Exception e) {

            System.out.println("Erro: " + e.getMessage());
        }
    }
}

public class Livro {

    private String titulo;

    private int copiasDisponiveis;

    public Livro(String titulo, int copiasDisponiveis) {

        this.titulo = titulo;

        this.copiasDisponiveis = copiasDisponiveis;
    }

    public boolean emprestar() {

        if (copiasDisponiveis > 0) {

            copiasDisponiveis--;

            return true;
        }

        return false;
    }

    public void devolver() {

        copiasDisponiveis++;
    }

    public void mostrarCopias() {

        System.out.println(
                "Cópias disponíveis: "
                        + copiasDisponiveis
        );
    }
}