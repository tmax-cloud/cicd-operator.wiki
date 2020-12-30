```yaml
apiVersion: cicd.tmax.io/v1
kind: IntegrationConfig
metadata:
  name: poc-cicd
spec:
  git:
    type: gitlab
    apiUrl: http://172.22.11.16
    repository: root/cicd-test
    token:
      valueFrom:
        secretKeyRef:
          name: bot-token
          key: token
  secrets:
    - name: hpcd-registry-asdasd
  workspaces:
    - name: s2i
      volumeClaimTemplate:
        spec:
          storageClassName: csi-cephfs-sc
          accessModes:
            - ReadWriteMany
          resources:
            requests:
              storage: 1Gi
  jobs:
    preSubmit:
      - name: unit-test
        image: maven:3.6.3-openjdk-16-slim
        script: |
          mvn test
        when:
          branch:
            - master
    postSubmit:
      - name: s2i
        image: tmaxcloudck/cicd-util:1.2.1
        script: |
          #!/bin/sh
          set -ex

          /cicd-util update-image-url

          /usr/local/bin/s2i --clearCache --loglevel=0 \
          build . tmaxcloudck/s2i-wildfly:latest \
          --as-dockerfile $(workspaces.s2i.path)/gen-source/Dockerfile.gen
        env:
          - name: SOURCE_PATH
            value: /tekton/home/integ-source
          - name: IMAGE_URL
            value: tmaxcloudck/cicd-test
          - name: TARGET_FILE
            value: $(workspaces.s2i.path)/image-url
        when:
          branch:
            - master
      - name: build-push-image
        image: quay.io/buildah/stable
        skipCheckout: true
        script: |
          IMAGE_URL=$(cat $(workspaces.s2i.path)/image-url)
          buildah bud --format docker --storage-driver=vfs -f ./Dockerfile.gen -t $IMAGE_URL .
          buildah push --storage-driver=vfs $IMAGE_URL docker://$IMAGE_URL
        workingDir: $(workspaces.s2i.path)/gen-source
        securityContext:
          privileged: true
        when:
          branch:
            - master
        after:
          - s2i
      - name: deploy
        image: hashicorp/terraform:0.14.3
        skipCheckout: true
        script: |
          IMAGE_URL=$(cat $(workspaces.s2i.path)/image-url)
        when:
          branch:
            - master
        after:
          - build-push-image
```