# 신한 PoC CI/CD 시나리오 가이드
> 아래 가이드는 하이퍼클라우드 레지스트리를 활용하는 예시로, 레지스트리 주소/Secret만 수정하면 Harbor를 활용하는 예시로도 활용 가능

> **시나리오**  
> 1. Merge Request가 만들어졌을 때 `mvn test`로 유닛 테스트
> 2. Merge Request가 승인돼 머지됐을 때 아래 태스크 순차적 실행
>   1. 빌드/배포 승인 요청 (Approval)
>   2. S2I를 통한 이미지 빌드 및 임시 레지스트리로 푸쉬
>   3. `ImageScanning` 기능을 이용한 이미지 스캐닝  
>     (본 예시에서는 threshold 400으로 설정해 스캐닝 통과하도록 설정)
>   4. 실제 타겟 레지스트리로 푸쉬
>   5. `ImageSignRequest` 기능을 이용한 이미지 사이닝
>   6. Terraform을 통한 Deployment/Service 생성

## Contents
- [사전 작업](#사전-작업)
- [본 시나리오](#본-시나리오)
- [원상 복구](#원상-복구)

## 사전 작업
> HCDC PoC 환경에는 `poc-cicd` 네임스페이스에 사전작업 돼있음

사전 작업은 깃랩 생성, 레지스트리 생성, Signer 생성 등을 수행함

### Step.1 GitLab 생성
https://github.com/tmax-cloud/hypercloud-operator/tree/master/_catalog_museum/gitlab 참조해 깃랩 인스턴스 생성

### Step.2 GitLab 계정 및 계정 토큰 생성 및 설정
1. GitLab 생성 이후 최초 접속 시 `admin@example.com` 계정의 패스워드 설정
2. `admin@example.com` 계정으로 로그인
3. 계정 Setting > Access Tokens 접속 (`http://접속URL/profile/personal_access_tokens`)
4. 아래 값 입력 후 `Create personal access token` 클릭
    - Name : 아무 값
    - Expires at : 공백
    - Scopes : `api`
5. 생성된 Token 값 복사 및 저장
6. `http://접속URL/admin/application_settings/network` > `Outbound requests` > `Allow requests to the local network from web hooks and services` 체크 후 `Save Changes` 클릭

### Step.3 GitLab 레포지토리 생성
1. 깃랩 메인 패이지 접속
2. `New project` 클릭
3. 아래 값 입력 후 `Create project` 클릭
    - Project name : cicd-test
4. `http://접속URL/root/cicd-test/-/settings/ci_cd#autodevops-settings` 접속해 `Autho DevOps`의 `Default to Autho DevOps pipeline` 체크 해제 후 `Save Changes` 버튼 클릭

### Step.4 Initial Commit 푸쉬
1. Git push
```bash
# 예제 프로젝트 다운로드
git clone https://github.com/sunghyunkim3/TomcatMavenApp ~/cicd-test
cd ~/cicd-test

# Step.1에서 생성한 깃랩에 업로드
git remote add gitlab http://접속URL/root/cicd-test.git
git push gitlab master -f
git checkout -b new-feat --track origin/test
git push gitlab new-feat
git checkout -b new-feat-no-bug --track origin/new-feat-no-bug
git push gitlab new-feat-no-bug
```
2. `http://접속URL/root/cicd-test/-/settings/repository` 접속해 `Protected Branchs`의 `master`브랜치 `Unprotect` 버튼 클릭

### Step.5 레지스트리 생성, 임시 레지스트리 생성
1. 타겟 레지스트리 생성
```bash
NAMESPACE=<네임스페이스>

curl -s https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/01-registry.yaml | \
sed "s/\$NAMESPACE/$NAMESPACE/g" | \
kubectl apply -f -
```

2. 임시 레지스트리 생성
```bash

NAMESPACE=<네임스페이스>

curl -s https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/02-temp-registry.yaml | \
sed "s/\$NAMESPACE/$NAMESPACE/g" | \
kubectl apply -f -
```

3. 레지스트리 .dockerconfigjson 통합
```bash
NAMESPACE=<네임스페이스>
TARGET_REG_URL=<타겟 레지스트리 URL>
TEMP_REG_URL=<임시 레지스트리 URL>

TARGET_CRED=$(kubectl -n $NAMESPACE get secret hpcd-registry-cicd-test -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | sed -n 's/.*"auth":"\([^"]*\)".*/\1/p')
TEMP_CRED=$(kubectl -n $NAMESPACE get secret hpcd-registry-cicd-test-tmp -o jsonpath='{.data.\.dockerconfigjson}' | base64 -d | sed -n 's/.*"auth":"\([^"]*\)".*/\1/p')

CFG="{\"auths\":{\"$TARGET_REG_URL\":{\"auth\":\"$TARGET_CRED\"}, \"$TEMP_REG_URL\":{\"auth\":\"$TEMP_CRED\"}}}"

cat <<EOY | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: hpcd-registry-cicd-test-integ
  namespace: $NAMESPACE
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: $(echo $CFG | base64 -w 0)
EOY
```

### Step.6 Secret 생성
```bash
# Git 시크릿 생성

NAMESPACE=<네임스페이스>
TOKEN=<Step.2에서 생성한 Access token>

curl -s https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/03-secret.yaml | \
sed "s/\$NAMESPACE/$NAMESPACE/g" | \
sed "s/\$TOKEN/$TOKEN/g" | \
kubectl apply -f -
```

### Step.7 ImageSigner/권한 생성
```bash
# ImageSigner 및 ClusterRoleBinding 생성

NAMESPACE=<네임스페이스>
curl -s https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/04-signer.yaml | \
sed "s/\$NAMESPACE/$NAMESPACE/g" | \
kubectl apply -f -
```

### Step.8 ServiceAccount/권한 생성
```bash
# Pipeline 중 빌드된 이미지를 Deployment/Service로 배포하기 위한 ServiceAccount 및 Role/RoleBinding 생성

NAMESPACE=<네임스페이스>

curl -s https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/05-role.yaml | \
sed "s/\$NAMESPACE/$NAMESPACE/g" | \
kubectl apply -f -
```

### Step.9 CI/CD Operator 설치
https://github.com/tmax-cloud/cicd-operator/blob/master/docs/installation.md 참조해 설치/email 설정

### Step.10 일반 유저 레포에 추가
1. Admin 유저 로그 아웃
2. 일반 유저 (e.g., sunghyun_kim3@tmax.co.kr)로 OIDC 로그인
   1. 로그인
   2. `http://<깃랩 URL>/profile` 접속
   3. Public email 본인 이메일로 설정
   4. 로그아웃
3. Admin 유저 로그인
4. 일반 유저를 cicd-test 레포지토리에 Maintainer 로 추가  
   `http://<깃랩 URL>/root/cicd-test/-/project_members` > Invite member
   - Gitlab member : 일반 유저 이메일 (e.g., sunghyun_kim3@tmax.co.kr)
   - Choose a role permission : Maintainer
   - Access expiration date : 공백

## 본 시나리오
본 시나리오에서는 `IntegrationConfig`를 생성해 깃 레포지토리에 CI/CD를 설정하고 실제 CI/CD가 진행됨을 보임

### Step.1 IntegrationConfig 생성
> 컨테이너 이미지 보안 > CI/CD 워크플로우를 위한 자동화 검사 기능 지원 요건
1. `ClusterTemplate` 생성
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/wiki/tmax-cloud/cicd-operator/files/06-integrationconfig-template.yaml
   ```
2. `TemplateInstance` 생성
   ```yaml
   apiVersion: tmax.io/v1
   kind: TemplateInstance
   metadata:
      name: cicd-poc-instance
      namespace: <네임스페이스>
   spec:
      clustertemplate:
         metadata:
            name: cicd-poc-template
      parameters:
      - name: GITLAB_URL
        value: <http://접속URL>
      - name: REGISTRY_URL
        value: <레지스트리 접속 URL>
      - name: TMP_REGISTRY_URL
        value: <임시 레지스트리 URL>
      - name: REGISTRY_CRED
        value: hpcd-registry-cicd-test-integ
      - name: APPROVAL_USER
        value: <승인할 유저 이름 e.g., admin@tmax.co.kr>
      - name: APPROVAL_EMAIL
        value: <승인할 유저 메일 주소 e.g., sunghyun_kim3@tmax.co.kr>
      - name: ELASTIC_URL
        value: <Elastic search client 서비스 주소 e.g., https://<노드 IP>:<노드 포트> >
   ```

### Step.2 IntegrationConfig Ready 확인
- HyperCloud > CI/CD > IntegrationConfig 중 `cicd-test`의 `.status.conditions` 중 `Ready` 상태가 `TRUE`인지 확인
- `http://<깃랩 접속 URL>/root/cicd-test/hooks` 접속해 하단 `Project Hooks`에 웹훅이 등록되었는지 확인

### Step.3 MergeRequest 생성
1. `http://<깃랩 접속 URL>/root/cicd-test/-/merge_requests/new` 접속해 아래 값 입력 후 `Compare branches and continue` 클릭
    - Source branch : `new-feat`
    - Target branch : `master`
2. `Delete source branch when merge request is accepted.`체크 해제 후 `Submit merge request` 클릭

### Step.4 CI 태스크 실행 상태 확인
1. `http://<깃랩 접속 URL>/root/cicd-test/-/merge_requests/1` 접속해 `Pipeline #1 running for ####` 확인
2. `#1` 클릭해 `test`라는 이름의 job 실행 확인
3. `test` 클릭해 job 진행 상황/로그 확인

### Step.5 SpotBugs Job 실패 확인
> 소스코드보안 > 정적 연계 분석 기법 제공

- `new-feat` 브랜치에는 SpotBugs에서 감지되는 분석 실패 요소가 있어 SpotBugs job 실패함
- 깃랩 페이지 또는 HyperCloud > CI/CD > PipelineRuns 통해 실패 확인 
- Kibana > Visualize > shinhan-poc-security-spotbugs-table 를 통해 디테일 확인
- 해당 Merge Request Close


- `new-feat-no-bug` 브랜치를 이용해 다시 Merge Request 생성 (Step.3, 4 반복)
- `new-feat-no-bug` 브랜치에는 분석 실패 요소가 없어 모든 Job 성공함
- 깃랩 페이지 또는 HyperCloud > CI/CD > PipelineRuns 통해 성공 확인
- Step.6 진행

### Step.6 MergeRequest Merge
> 진행 시 Admin이 아닌 일반 유저로 접속해 진행  
Approval 결과 이메일이 Merge를 클릭한 유저의 Keycloak ID (~~@tmax.co.kr)로 전송되기 때문.  

`http://<깃랩 접속 URL>/root/cicd-test/-/merge_requests/1` 접속해 `Merge` 클릭 (CI 태스크가 끝나지 않아도 `Merge Immediately` 클릭 시 머지 가능)

### Step.7 CI 태스크 실행 상태 확인
1. `http://<깃랩 접속 URL>/root/cicd-test` 접속해 최신 커밋 클릭
2. `Pipeline #2 running for ####` 확인
3. `#2` 클릭해 `approval` job 실행 확인
4. job 클릭해 job 진행 상황/로그 확인

### Step.8 승인
1. HyperCloud > CI/CD > 파이프라인 승인에 새로운 `Approval` 생성 확인
2. Step.1에서 명시한 `APPROVAL_EMAIL` 주소에 승인 요청 메일 도착 확인
3. HyperCloud > CI/CD > 파이프라인 승인 > Action > 승인
4. Step.1에서 명시한 `APPROVAL_EMAIL` 주소에 승인 결과 메일 도착 확인

### Step.9 나머지 태스크 실행 확인
1. `http://<깃랩 접속 URL>/root/cicd-test` 접속해 최신 커밋 클릭
2. `Pipeline #2 running for ####` 확인
3. `#2` 클릭해 `s2i` `build-push-image` `scan` `sign` `deploy` 등 job 실행 확인
4. job 클릭해 job 진행 상황/로그 확인  
   (HyperCloud > CI/CD > PipelineRun 또는 HyperCloud > Workloads > Pod 에서도 확인 가능)

### Step.10 이미지 사인/스캔 결과 확인
- 이미지 스캔 : Kibana 접속해  로그 확인
   > 컨테이너 이미지 보안 > 전체 또는 개별 이미지에 대한 취약점 검사 기능 제공 요건
- 이미지 사인 : HyperCloud > Image > Registry > Repository 확인

### Step.11 Deployment 생성 확인
- HyperCloud > Workload > Deployment 중 `cicd-test` 확인
- HyperCloud > Network > Service 중 `cicd-test`의 NodePort 확인
- 브라우저로 접속해 동작 확인 (e.g., `http://노드IP:NodePort/TomcatMavenApp-2.0/`)

### Step.12 ZAP 결과 확인
- ZAP 태스크 실행 성공 확인
- Kibana 접속해 Visualize > shinhan-poc-security-zap-table에서 ZAP 결과 확인

## 원상 복구
본 시나리오 실행 이후 다시 실행하고 싶은 경우 아래 Step 수행

### Step.1 IntegrationConfig 삭제
1. 템플릿 인스턴스 삭제  
**(캐싱된 메이븐 패키지들을 유지하고 싶다면 이 스텝 및 본 시나리오 Step.1 스킵)**
```bash
NAMESPACE=<네임스페이스>
kubectl -n $NAMESPACE delete templateinstance cicd-poc-instance
```
2. IntegrationConfig 삭제 확인
3. PVC 삭제 확인

### Step.2 Git 원상 복구
[사전작업 Step.4](#step4-initial-commit-푸쉬) 다시 실행 (`git push gitlab master -f`만 실행해도 됨)

### Step3. GitLab Commit Pipeline 삭제
`http://<GitLab URL>/root/cicd-test/pipelines` 접속해 모든 Pipeline Delete

### Step.4 Deployment/Service 삭제
- HyperCloud > Workload > Deployment 중 `cicd-test` 삭제
- HyperCloud > Network > Service 중 `cicd-test`삭제
