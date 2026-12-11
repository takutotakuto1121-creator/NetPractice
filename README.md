*This project has been created as part of the 42 curriculum by tsugimot.*

**English** | [日本語](README_ja.md)

# NetPractice

## Description
NetPractice is a project for learning the basics of TCP/IP networking through 10 levels of exercises in the browser.
In each level you set IP addresses, subnet masks and routes so that every host can communicate as required.

## Instructions
### Run
```sh
tar -xzf net_practice.1.10.tgz
cd net_practice && ./run.sh
```
`run.sh` starts a local server with `python3 -m http.server` and opens the exercise page in your browser (stop it with `Ctrl-C`).
Enter your login on the page and choose **Training** to practice (**Evaluation** during the defense).

### Export a configuration
After clearing a level, press **Get my config** at the bottom of the page to download `levelN.json`.

### Submission
Place the 10 exported configuration files (`level1.json` to `level10.json`, one per level) at the root of the repository.

### Explanations
- Concepts: [Network basics](docs/network_basics.md) / [OSI reference model](docs/OSI_reference_model.md) / [Physical layer](docs/cables_and_network_equipment.md) / [Ethernet](docs/ethernet.md) / [Internet layer](docs/internet.md) / [Transport layer](docs/transport.md)
- Levels: [1](docs/level1.md) [2](docs/level2.md) [3](docs/level3.md) [4](docs/level4.md) [5](docs/level5.md) [6](docs/level6.md) [7](docs/level7.md) [8](docs/level8.md) [9](docs/level9.md) [10](docs/level10.md)

## Resources
### Networking concepts studied
TCP/IP addressing, subnet masks (CIDR), default gateways, routers and switches, routing tables, private / public IP addresses, and the layers of the OSI model.

### References
- [インフラエンジニアを目指すための「ネットワーク(CCNA)」学習 (YouTube, Japanese)](https://youtube.com/playlist?list=PLXXalsdlzX-J7AUuw2zSHit5nRUZ3eDdz)
- [Web教材 − ネットワーク (Japanese)](http://www.kogures.com/hitoshi/webtext/index.html)
- [CCNA イージス (Japanese)](https://www.infraexpert.com/info/ccnaz7.html)

### Use of AI
- Help understanding concepts (questions about subnet calculation and how routing works)
- Help structuring and writing the README, and translating the documentation into English
- The configuration values for each level were calculated and entered by myself.
