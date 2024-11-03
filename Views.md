# Views

## Introduction

We will use a combination of the C4 and 4+1 View Model to represent the system architecture.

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

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%201/VLN1.png)

2. **Process View**

- Authenticate

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%201/VPN1%20Auth.png)

- Lending a Book

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%201/VPN1.png)

3. **Implementation View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%201/VIN1.png)

4. **Physical View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%201/VFN1.png)

### Level 2
5. **Logical View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%202/VLN2.png)

6. **Process View**

- Authenticate

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%202/VPN2%20Auth.png)

- Lending a Book

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%202/VPN2.png)

7. **Implementation View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%202/VIN2.png)

8. **Physical View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%202/VFN2.png)

### Level 3

9. **Process View**

- Auth User

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%203/VPN3%20Auth.png)

- Lending a Book

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%203/VPN3.png)

10. **Implementation View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%203/VIN3.png)

### Level 4
12. **Logical View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%203/VLN3.png)

13. **Process View**

- Authenticate

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%204/VPN4%20Auth.png)

- Lending a Book

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%204/VPN4.png)

14. **Implementation View**

![](https://github.com/M0un0W/M1D_1240464_1240479/blob/main/Views/System-As-Is/Level%204/VIN4.png)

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
