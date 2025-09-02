# Projeto: Criação de Load Balancer Interno no Azure  

## 📌 Descrição  
Este projeto tem como objetivo a criação de um **Load Balancer interno** no **Microsoft Azure**, responsável por distribuir tráfego entre duas máquinas virtuais (VMs) configuradas com servidores **Apache**.  

A arquitetura também inclui um **Bastion Host** para acesso seguro às VMs e configurações de rede com **NSG (Network Security Group)** para controle de tráfego.  

---

## 🚀 Recursos Criados  

1. **Grupo de Recursos (Resource Group)**  
   - Estrutura lógica para gerenciar todos os recursos do projeto.  

2. **Rede Virtual (VNET) e Subnet**  
   - Criação da **VNET**.  
   - Criação de uma **SUBNET dedicada** ao Load Balancer.  

3. **Network Security Group (NSG)**  
   - Configuração de regras de segurança.  
   - Regra de **entrada (inbound)** para liberar a porta **80 (HTTP)**.  
   - Associação do NSG à **VNET** e à **SUBNET**.  

4. **Máquinas Virtuais (VMs)**  
   - Criação de **2 VMs Linux** para rodar o servidor **Apache**, configuradas via script de inicialização.  
   - Criação de **1 VM adicional** para acesso administrativo ao Load Balancer.  

5. **Azure Bastion**  
   - Implantação do **Bastion** na rede virtual para acesso seguro às VMs sem necessidade de IP público.  

6. **Load Balancer Interno**  
   - Configuração de **IP interno**.  
   - Criação de **Backend Pools** contendo as VMs criadas.  
   - Criação de **Inbound Rules** para rotear o tráfego HTTP (porta 80) entre as VMs.  

---

## 🛠️ Passo a Passo (Resumo)  

1. Criar um **Resource Group**.  
2. Criar uma **VNET** e **Subnet**.  
3. Configurar o **NSG** e liberar a **porta 80**.  
4. Criar as **2 VMs Linux** com Apache instalado via script.  
5. Criar uma **VM adicional** para administração.  
6. Configurar o **Azure Bastion** para acesso seguro.  
7. Criar o **Load Balancer interno**:  
   - Definir **IP interno**.  
   - Associar as VMs ao **Backend Pool**.  
   - Configurar **Inbound Rule** para tráfego HTTP.  

---

## 📂 Estrutura do Projeto  

```
/projeto-loadbalancer-azure
│── README.md
│── scripts/
│    └── apache-install.sh   # Script para instalação e configuração do Apache nas VMs
│── arquitetura.png          # Diagrama da arquitetura do projeto
```

---

## 🖥️ Tecnologias Utilizadas  

- Microsoft Azure  
- Azure Bastion  
- Load Balancer Interno  
- Virtual Network (VNET)  
- Network Security Group (NSG)  
- Apache HTTP Server  

---

## 📊 Arquitetura  

A arquitetura criada neste projeto garante:  
- **Segurança**: uso de Bastion para evitar exposição de IP público.  
- **Alta Disponibilidade**: balanceamento de carga entre as duas VMs Apache.  
- **Escalabilidade**: possibilidade de adicionar mais VMs no Backend Pool.  

---

## ✅ Resultado Esperado  

- O tráfego HTTP (porta 80) será balanceado entre as duas VMs Apache.  
- As VMs só serão acessíveis de forma segura via **Azure Bastion**.  
- O ambiente estará segmentado e protegido via **NSG**.  
