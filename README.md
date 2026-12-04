# Exercism Solutions

Multi-track programming exercise solutions on [Exercism](https://exercism.org) across **Java**, **JavaScript**, and **Python**.

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](java/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](javascript/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](python/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## Repository Structure

```text
ExercismSolutions/
├── java/
│   └── basics/
│       └── TwoFer.java
├── javascript/
│   └── fundamentals/
│       └── annalyns-infiltration.js
├── python/
│   └── basics/
│       └── lasagna.py
├── AGENTS.md
├── LICENSE
├── PRD.md
├── TODO.md
└── README.md
```

## Completed Tracks

| Language | Topic | Exercise | File |
|---|---|---|---|
| Java | Basics | Two-Fer | [TwoFer.java](java/basics/TwoFer.java) |
| JavaScript | Fundamentals | Annalyn's Infiltration | [annalyns-infiltration.js](javascript/fundamentals/annalyns-infiltration.js) |
| Python | Basics | Guido's Gorgeous Lasagna | [lasagna.py](python/basics/lasagna.py) |

## Verification

```bash
# Clone
git clone https://github.com/harinish45/ExercismSolutions.git
cd ExercismSolutions

# Java (compile to a temp output directory to avoid leaving .class artifacts)
javac -d /tmp/exercism-java java/basics/TwoFer.java

# JavaScript (ESM check)
node --input-type=module -e "import { canExecuteFastAttack } from './javascript/fundamentals/annalyns-infiltration.js'; console.log(canExecuteFastAttack(false));"

# Python
python -c "import sys; sys.path.insert(0, 'python/basics'); import lasagna; print(lasagna.bake_time_remaining(30))"
```

## Author & License

Maintained by [@harinish45](https://github.com/harinish45) ([LinkedIn](https://linkedin.com/in/mrharinish/)). Licensed under the [MIT License](LICENSE).
