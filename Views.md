# Views

## Introduction

We will use a combination of the C4 and 4+1 View Model to represent the system architecture.
![](C:\Users\IvoTrigoMoutinho\Desktop\1º Ano\1º Semestre\ARQSOFT\Repositorio\M1D_1240464_1240479\Views\System-As-Is\Level 1\VLN1.png)
### C4 Model:
**Level 1**: System Context
**Level 2**: Containers (applications and databases)
**Level 3**: Components (within each container)
**Level 4**: Code (detailed source code structure)
### 4+1 View Model:
**Logical View**: Represents the system’s functional structure (e.g., class diagrams).
**Process View**: Describes the runtime interactions between system components.
**Development View**: Describes the organization of the system in its development environment (e.g., modules, packages).
**Physical View**: Represents the deployment environment and hardware.
**Scenarios View**: Describes real-world use cases or scenarios that tie all the views together.

We will use UML diagrams for visual modeling.

## System-As-Is

### Level 1
1. **Logical View**

![Captura de ecrã 2024-10-16 110612](https://github.com/user-attachments/assets/4b416855-eaba-4bb5-985f-52606bd5beec)

2. **Process View**

- Authenticate

![Captura de ecrã 2024-10-16 163827](https://github.com/user-attachments/assets/5d389498-e3a1-4139-a232-843a03446641)

- Lending a Book

![Captura de ecrã 2024-10-16 110534](https://github.com/user-attachments/assets/49674cce-13df-4c27-92e1-0d4d14bc7f56)

3. **Implementation View**

![Captura de ecrã 2024-10-16 110743](https://github.com/user-attachments/assets/70171928-376f-478f-b72f-688cee0288fe)

4. **Physical View**

![Captura de ecrã 2024-10-17 113742](https://github.com/user-attachments/assets/3baa85f5-0305-49e5-af02-54320244291f)

### Level 2
5. **Logical View**

![Captura de ecrã 2024-10-16 110626](https://github.com/user-attachments/assets/fa8d5918-9ca4-4cee-b27b-fb0576904a69)

6. **Process View**

- Authenticate

![Captura de ecrã 2024-10-16 163852](https://github.com/user-attachments/assets/9122b0f1-32ca-47bd-8ee5-b484ad480c7d)

- Lending a Book

![Captura de ecrã 2024-10-16 110525](https://github.com/user-attachments/assets/43b4a1bd-0486-40f6-be3d-f48033797c00)

7. **Implementation View**

![Captura de ecrã 2024-10-16 110751](https://github.com/user-attachments/assets/bbe52b38-1863-4e13-a7c7-64f7450067a4)

8. **Physical View**

![image](https://github.com/user-attachments/assets/e1241b56-9fd2-4be5-b279-7112d19e2f03)

### Level 3

9. **Process View**

- Auth User

![Captura de ecrã 2024-10-16 163924](https://github.com/user-attachments/assets/c5093779-4534-47fb-aaa3-0442aa7fd353)

- Lending a Book

![Captura de ecrã 2024-10-17 110138](https://github.com/user-attachments/assets/0a9248df-5067-4182-8b8b-96b2726c0413)

10. **Implementation View**

![Captura de ecrã 2024-10-16 110807](https://github.com/user-attachments/assets/0d371917-6c57-4a92-a264-6cba915944dd)

### Level 4
12. **Logical View**

![Captura de ecrã 2024-10-16 110654](https://github.com/user-attachments/assets/51050585-8ff3-4839-878f-d9e8ec110b47)

13. **Process View**

- Authenticate

![Captura de ecrã 2024-10-16 163946](https://github.com/user-attachments/assets/6bfa0d6f-205d-43dc-8719-c905ed662be9)

- Lending a Book

![Captura de ecrã 2024-10-16 110505](https://github.com/user-attachments/assets/aca8e40e-2196-40e7-a6dc-9a7044359b14)

14. **Implementation View**

![Captura de ecrã 2024-10-16 110816](https://github.com/user-attachments/assets/8c518a62-58f4-4457-8747-aedb8b83c016)

## System-To-Be

### Level 1
1. **Logical View**

![Captura de ecrã 2024-10-16 110620](https://github.com/user-attachments/assets/be090e76-9019-4a68-a53e-6bde7ff7c125)

2. **Process View**

- Authenticate

- Lending a Book

3. **Implementation View**

4. **Physical View**

### Level 2
5. **Logical View**

![Captura de ecrã 2024-10-16 110636](https://github.com/user-attachments/assets/488c9bf6-8941-41ec-bef5-ac893aca55c6)

6. **Process View**

- Authenticate

- Lending a Book

7. **Implementation View**

8. **Physical View**

![image](https://github.com/user-attachments/assets/834afe84-1db4-4e83-b4a2-3726d16c70c4)

### Level 3

9. **Process View**

- Auth User

- Lending a Book

10. **Implementation View**

11. **Physical View**

### Level 4
12. **Logical View**

![Captura de ecrã 2024-10-16 110733](https://github.com/user-attachments/assets/a267f490-5a9c-4d31-bfe0-c200d0b84bb4)

13. **Process View**

- Authenticate

- Lending a Book

14. **Implementation View**

15. **Physical View**


# Mapping between Views

## System-As-Is

### Level 1

1. **Logic View - Implementation View**

![Captura de ecrã 2024-10-27 111531](https://github.com/user-attachments/assets/b312a606-a548-4b00-9f6b-a41aabe77313)

2. **Implementation View - Physical View**

### Level 2

3. **Logic View - Implementation View**

![Captura de ecrã 2024-10-27 111827](https://github.com/user-attachments/assets/b8a028fc-10d7-4a34-ab25-74f7f989a67e)

4. **Implementation View - Physical View**

### Level 3

5. **Logic View - Implementation View**
6. **Implementation View - Physical View**
 
### Level 4

7. **Logic View - Implementation View**

![Captura de ecrã 2024-10-27 112307](https://github.com/user-attachments/assets/7fd38478-8a9a-4763-9665-761fed570a52)

8. **Implementation View - Physical View**

## System-To-Be

### Level 1

1. **Logic View - Implementation View**
2. **Implementation View - Physical View**

### Level 2

3. **Logic View - Implementation View**
4. **Implementation View - Physical View**

### Level 3

5. **Logic View - Implementation View**
6. **Implementation View - Physical View**
 
### Level 4

7. **Logic View - Implementation View**
8. **Implementation View - Physical View**
