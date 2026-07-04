# GitHub Kubernetes ImagePullBackOff Runbook

## Problem

A Kubernetes pod is failing with ImagePullBackOff or ErrImagePull.

## Meaning

ImagePullBackOff means Kubernetes is unable to pull the container image from the container registry.

## Common Causes

1. Image name is incorrect.
2. Image tag does not exist.
3. Container registry credentials are missing.
4. Image pull secret is not attached to the service account.
5. Network access to the registry is blocked.
6. Registry rate limit is reached.

## Troubleshooting Commands

Check pod status:

kubectl get pods -n <namespace>

Describe the pod:

kubectl describe pod <pod-name> -n <namespace>

Check image name:

kubectl get pod <pod-name> -n <namespace> -o yaml

Check image pull secrets:

kubectl get secret -n <namespace>

Check service account:

kubectl get serviceaccount <service-account-name> -n <namespace> -o yaml

## Basic Fix

Verify the image name, image tag, registry credentials, and imagePullSecrets configuration.
