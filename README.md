
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// ================== Book Class ==================
class Book {
private:
    string title;
    string author;
    bool available;

public:
    Book(string t, string a) {
        title = t;
        author = a;
        available = true;
    }

    string getTitle() { return title; }
    string getAuthor() { return author; }
    bool isAvailable() { return available; }

    void borrowBook() { available = false; }
    void returnBook() { available = true; }
};

// ================== User Class ==================
class User {
private:
    string name;
    vector<string> borrowedBooks;

public:
    User(string n) { name = n; }

    string getName() { return name; }

    void borrowBook(string bookTitle) {
        borrowedBooks.push_back(bookTitle);
    }

    void returnBook(string bookTitle) {
        for (auto it = borrowedBooks.begin(); it != borrowedBooks.end(); ++it) {
            if (*it == bookTitle) {
                borrowedBooks.erase(it);
                break;
            }
        }
    }

    void showBorrowedBooks() {
        cout << name << " has borrowed: ";
        if (borrowedBooks.empty()) {
            cout << "None";
        } else {
            for (string book : borrowedBooks) cout << book << " ";
        }
        cout << endl;
    }
};

// ================== Library Class ==================
class Library {
private:
    vector<Book> books;
    vector<User> users;

public:
    void addBook(string title, string author) {
        books.push_back(Book(title, author));
    }

    void showBooks() {
        cout << "\nLibrary Books:\n";
        for (Book &b : books) {
            cout << b.getTitle() << " by " << b.getAuthor();
            cout << (b.isAvailable() ? " (Available)" : " (Borrowed)") << endl;
        }
    }

    void addUser(string name) {
        users.push_back(User(name));
    }

    User* findUser(string name) {
        for (auto &u : users) {
            if (u.getName() == name) return &u;
        }
        return nullptr;
    }

    Book* findBook(string title) {
        for (auto &b : books) {
            if (b.getTitle() == title) return &b;
        }
        return nullptr;
    }

    void borrowBook(string userName, string bookTitle) {
        User* u = findUser(userName);
        Book* b = findBook(bookTitle);

        if (u && b && b->isAvailable()) {
            b->borrowBook();
            u->borrowBook(bookTitle);
            cout << userName << " borrowed " << bookTitle << endl;
        } else {
            cout << "Borrowing failed (user/book issue or book unavailable)." << endl;
        }
    }

    void returnBook(string userName, string bookTitle) {
        User* u = findUser(userName);
        Book* b = findBook(bookTitle);

        if (u && b && !b->isAvailable()) {
            b->returnBook();
            u->returnBook(bookTitle);
            cout << userName << " returned " << bookTitle << endl;
        } else {
            cout << "Return failed (user/book issue or book not borrowed)." << endl;
        }
    }
};

// ================== Test Cases ==================
#ifdef TEST_MODE
void runTests() {
    Library lib;
    lib.addBook("1984", "George Orwell");
    lib.addBook("C++ Primer", "Stanley Lippman");
    lib.addUser("Alice");
    lib.addUser("Bob");

    // Test 1: Borrow book
    lib.borrowBook("Alice", "1984");
    lib.showBooks();

    // Test 2: Try borrowing unavailable book
    lib.borrowBook("Bob", "1984");

    // Test 3: Return book
    lib.returnBook("Alice", "1984");
    lib.showBooks();

    // Test 4: Borrow again
    lib.borrowBook("Bob", "1984");
    lib.showBooks();
}
#endif

// ================== Main Program ==================
int main() {
#ifndef TEST_MODE
    Library lib;
    lib.addBook("1984", "George Orwell");
    lib.addBook("C++ Primer", "Stanley Lippman");
    lib.addUser("Alice");

    int choice;
    string name, title, author;

    while (true) {
        cout << "\n--- Library Menu ---\n";
        cout << "1. Add Book\n2. Show Books\n3. Borrow Book\n4. Return Book\n5. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;

        if (choice == 1) {
            cout << "Enter title: ";
            cin.ignore();
            getline(cin, title);
            cout << "Enter author: ";
            getline(cin, author);
            lib.addBook(title, author);
        }
        else if (choice == 2) {
            lib.showBooks();
        }
        else if (choice == 3) {
            cout << "Enter user name: ";
            cin >> name;
            cout << "Enter book title: ";
            cin.ignore();
            getline(cin, title);
            lib.borrowBook(name, title);
        }
        else if (choice == 4) {
            cout << "Enter user name: ";
            cin >> name;
            cout << "Enter book title: ";
            cin.ignore();
            getline(cin, title);
            lib.returnBook(name, title);
        }
        else if (choice == 5) {
            break;
        }
    }
#else
    runTests();
#endif
    return 0;
}
