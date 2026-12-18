# Java

Introductory **Java** exercises and notes from my studies, covering the first steps with the language and the basics of object-oriented programming.

If you are new here: Java is an object-oriented language that runs on the Java Virtual Machine (JVM). This repository contains small programs used to practice the language, including "Hello, World!" examples, an Eclipse project that models a simple bank account with encapsulation, and notes about threads.

## Contents

| Path | Description |
| :--- | :--- |
| \`Exercícios/HelloWorld.java\` | First Java program, printing a greeting to the console |
| \`Others/HelloWorld.java\` | Another copy of the first Java program |
| \`Exercícios/Introducao/bytebank1-encapsulado/\` | Eclipse project **ByteBank** with encapsulation: \`Conta\` (account with balance, branch, number, holder and deposit, withdrawal and transfer operations, plus getters and setters), \`Cliente\`, \`TestaValores\` and \`TesteGetSet\` |
| \`Exercícios/Introducao/ByteBank/\` | Empty folder reserved for the ByteBank example |
| \`Others/Threads.txt\` | Notes with an example of threads in Java (\`ContadorPar\` and \`ContadorImpar\` extending \`Thread\`) |

## Repository structure

\`\`\`text
.
├── Exercícios/
│   ├── HelloWorld.java
│   └── Introducao/
│       ├── ByteBank/
│       └── bytebank1-encapsulado/
│           └── src/
│               ├── Cliente.java
│               ├── Conta.java
│               ├── TestaValores.java
│               └── TesteGetSet.java
├── Others/
│   ├── HelloWorld.java
│   └── Threads.txt
└── README.md
\`\`\`

## How to run

Install a JDK (Java Development Kit) and compile the files from the command line:

\`\`\`bash
git clone https://github.com/MyNameIsGustavo/Java.git
cd Java

# Hello, World!
javac "Exercícios/HelloWorld.java"
java -cp "Exercícios" Main

# ByteBank example
cd "Exercícios/Introducao/bytebank1-encapsulado/src"
javac *.java
java TestaValores
\`\`\`

The \`bytebank1-encapsulado\` folder is an Eclipse project and can also be imported into Eclipse.

## Related repositories

- [POO](https://github.com/MyNameIsGustavo/POO): object-oriented programming projects in Java.
- [Beecrowd](https://github.com/MyNameIsGustavo/Beecrowd): solved problems, including some in Java.
