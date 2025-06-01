# Currie

Currie is a powerful CLI tool for cloud resource provisioning, built with [Cobra](https://github.com/spf13/cobra) and [Terraform](https://www.terraform.io/). It streamlines infrastructure management by introducing organizational controls, automation, and Kubernetes-native extensions.

## 🚀 Features

- **Namespacing**: Isolate and organize resources by logical boundaries to support multi-tenant environments.
- **Quotas**: Enforce resource limits per namespace to prevent over-provisioning and ensure fair usage.
- **Department & Billing Code Tracking**: Tag and track resources by department and billing codes for accurate cost attribution.
- **CurrieKube**: Kubernetes-native extension of Currie, enabling declarative resource provisioning via CRDs and Operators.
- **CRDs (Custom Resource Definitions)**: Define custom resource types for provisioning workflows directly in Kubernetes.
- **Operator**: Automate resource lifecycle management using Kubernetes Operators powered by Currie.

## 🛠️ Installation

```bash
git clone https://github.com/your-org/currie.git
cd currie
make install
```

## 📦 Usage

```bash
currie provision --namespace finance --quota 10 --billing-code FIN123
```

Use `currie --help` to explore all available commands and flags.

## 🌐 CurrieKube Integration

To enable Kubernetes-native provisioning:

1. Deploy the CurrieKube Operator:
   ```bash
   kubectl apply -f deploy/operator.yaml
   ```

2. Define your resource using a CRD:
   ```yaml
   apiVersion: currie.io/v1alpha1
   kind: ResourceProvision
   metadata:
     name: finance-db
     namespace: finance
   spec:
     quota: 10
     billingCode: FIN123
   ```

3. Apply the CRD:
   ```bash
   kubectl apply -f finance-db.yaml
   ```

## 📚 Documentation

- [Getting Started](docs/getting-started.md)
- [CurrieKube Guide](docs/curriekube.md)
- [CRD Reference](docs/crds.md)
- [Operator Architecture](docs/operator.md)

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
```
