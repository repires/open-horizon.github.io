---
title: Installing an AWS EKS cluster
description: Documentation for installing an Amazon EKS cluster as an edge cluster
nav_order: 8
parent: Installing edge clusters
years: 2022 - 2026
lastupdated: 2026-12-13
---
# Install an AWS EKS cluster

This page describes how to install an Amazon EKS cluster for use as an edge cluster.

## Provision the EKS cluster

Provision an EKS cluster using the official AWS documentation. The recommended method is using `eksctl`:

```bash
eksctl create cluster --name <cluster-name> --region <region-code>
```

This creates a managed node group and Kubernetes control plane. See the [AWS EKS getting started guide](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eks.html) for details.

## Configure kubectl and AWS CLI

Install the AWS CLI and `kubectl` on the admin host. Then configure kubectl to use the new cluster:

```bash
aws eks update-kubeconfig --region <region-code> --name <cluster-name>
```

Verify the cluster is ready:

```bash
kubectl get nodes
kubectl get storageclass
```

If no default StorageClass exists, set `EDGE_CLUSTER_STORAGE_CLASS` to a valid class (e.g., `gp3`) or create a new one. See the [AWS EBS CSI driver documentation](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) for details.

## Choose a registry

Choose how your edge cluster will access container images:

- **Remote registry (ECR)**: Configure variables in `setting_remote_image_registry.md` with ECR credentials and repository URL.
- **Local registry**: Set up a local registry as described in `setup_k3s_image_registry.md` or `setting_remote_image_registry.md`.

## Install the agent

Install the Open Horizon agent on the EKS cluster. See the generic agent installation instructions in [Installing the agent on an edge cluster](https://docs.open-horizon.io/docs/installing_agent_on_edge_cluster.md).

---

-- hive: backend=omp model=9router/hive-free effort=default