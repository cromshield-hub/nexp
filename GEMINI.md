# GEMINI.md

Multi-NVMe Manager for NVMe Test platform writtenn in c++.

## Project Overview
- **Name:** nvme_zip
- **Status:** Empty / Initializing
- **Purpose:**
    . 나는 c++로 NVMe 평가를 하기 위한 Platform을 만들어야해. Multi-thread를 이용해서 heavy io와 admin 등을 보내야하지.
    . 하나의 nvme를 여러 thread가 열 때 공통적인 정보 (id ctrl, id ns, pci 등) 를 서로 공유할 수 있는 요소가 필요해.
    . 그 정보는 최신 정보를 유지하도록 노력해야하며 (스스로가 아니라, 누군가 명시적으로 업데이트 할거야.), thread가 요청할 때는 그 시점의 snapshot을 주는 거지. 그 정보에는 시점 정보도 포함되어, 나중에 out-dated 된거다라는 것을 알수 있게 돼.
    . 이 manager는 동시에 여러 nvme를 관리해. cns, mfnd, sriov, dual port 등. 그에 따라 physical device가 여러개의 pf 혹은 vf로 나눠지는 것도 자료구조로 지원할 수 있어야해.
    . 초기에 config 등을 이용해서 id:0, bus:x, type:cns 이런 정보가 올거야. tc에서 accessor통해 원하는 애를 접근하기 편해야지.


## Tech Stack (Initial)
[TODO: Define the primary languages, frameworks, and tools]

## Getting Started
### Prerequisites
- [TODO: List required tools (e.g., Node.js, Python, Go, etc.)]

### Setup
[TODO: Document the steps to initialize the environment]

## Development Workflow
### Build and Run
- **Build:** [TODO]
- **Run:** [TODO]
- **Test:** [TODO]

### Conventions
- **Style:**
    . small cases for file name, folder name, namespace
    . class name, function name use camel cases(? Start with Capital)
    . variable name use snake. class member var is ended with _.

- **Testing:** [TODO]
