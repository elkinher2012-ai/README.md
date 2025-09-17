/**
 * Clase MyStack
 * Implementación manual de una pila genérica usando nodos enlazados.
 * Incluye operaciones básicas: push, pop, peek e isEmpty.
 */
public class MyStack<T> {
    private Node<T> top;  // referencia al último elemento agregado
    private int size = 0;

    // Clase interna para representar cada nodo
    private static class Node<T> {
        T data;
        Node<T> next;
        Node(T data) { this.data = data; }
    }

    // Agregar un elemento en la cima
    public void push(T item) {
        Node<T> n = new Node<>(item);
        n.next = top;
        top = n;
        size++;
    }

    // Quitar y devolver el elemento superior
    public T pop() {
        if (isEmpty()) throw new IllegalStateException("La pila está vacía");
        T value = top.data;
        top = top.next;
        size--;
        return value;
    }

    // Devolver el elemento superior sin eliminarlo
    public T peek() {
        if (isEmpty()) throw new IllegalStateException("La pila está vacía");
        return top.data;
    }

    // Verificar si la pila está vacía
    public boolean isEmpty() {
        return top == null;
    }

    // Devolver el tamaño
    public int size() {
        return size;
    }

    // Vaciar la pila
    public void clear() {
        top = null;
        size = 0;
    }
}


import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

/**
 * Clase TextEditor
 * Editor de texto en consola con opciones:
 * - Escribir texto
 * - Deshacer última acción
 * - Rehacer acción deshecha
 * - Mostrar documento
 * - Salir
 */
public class TextEditor {
    private final List<String> document;
    private final MyStack<String> doneStack;
    private final MyStack<String> undoneStack;

    public TextEditor() {
        document = new ArrayList<>();
        doneStack = new MyStack<>();
        undoneStack = new MyStack<>();
    }

    // Escribir texto en el documento
    public void writeLine(String line) {
        document.add(line);
        doneStack.push(line);
        undoneStack.clear(); // al escribir algo nuevo, ya no se puede rehacer lo anterior
    }

    // Deshacer última acción
    public boolean undo() {
        if (doneStack.isEmpty()) return false;
        String last = doneStack.pop();
        if (!document.isEmpty()) {
            document.remove(document.size() - 1);
        }
        undoneStack.push(last);
        return true;
    }

    // Rehacer última acción deshecha
    public boolean redo() {
        if (undoneStack.isEmpty()) return false;
        String action = undoneStack.pop();
        document.add(action);
        doneStack.push(action);
        return true;
    }

    // Mostrar documento actual
    public void showDocument() {
        System.out.println("----- Documento (" + document.size() + " líneas) -----");
        if (document.isEmpty()) {
            System.out.println("(vacío)");
        } else {
            for (int i = 0; i < document.size(); i++) {
                System.out.println((i + 1) + ": " + document.get(i));
            }
        }
        System.out.println("-------------------------------------");
    }

    // Menú principal
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        TextEditor editor = new TextEditor();

        System.out.println("=== Editor de Texto con Pilas ===");
        System.out.println("Opciones: 1) Escribir  2) Deshacer  3) Rehacer  4) Mostrar  5) Salir");

        while (true) {
            System.out.print("Selecciona opción (1-5): ");
            String input = sc.nextLine().trim();

            switch (input) {
                case "1":
                    System.out.print("Escribe la línea: ");
                    String line = sc.nextLine();
                    editor.writeLine(line);
                    System.out.println("Línea añadida.");
                    break;
                case "2":
                    if (editor.undo()) System.out.println("Última acción deshecha.");
                    else System.out.println("Nada que deshacer.");
                    break;
                case "3":
                    if (editor.redo()) System.out.println("Acción rehecha.");
                    else System.out.println("Nada que rehacer.");
                    break;
                case "4":
                    editor.showDocument();
                    break;
                case "5":
                    System.out.println("Saliendo...");
                    sc.close();
                    return;
                default:
                    System.out.println("Opción no válida. Usa 1-5.");
            }
        }
    }
}

