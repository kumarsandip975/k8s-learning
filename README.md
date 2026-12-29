# k8s-learning
My Learning k8s learning

##commit via PR
git checkout main && git pull
git checkout -b improve-readme
git add README.md
git commit -m "Document project in README"
git push -u origin improve-readme

##GIT PULL AND PUSH
git checkout main
git pull
git checkout -b feature/test
git add .github/workflows/deploy-test.yaml service.yaml
git commit -m "Apply Service in deploy workflow"
git push -u origin feature/test
git push --force-with-lease

#K8s commands - 
cd ~/k8s-learning
kubectl apply -f config.yaml
kubectl apply -f web.yaml
kubectl apply -f service.yaml
kubectl port-forward service/web 8080:80
kubectl get pods
kubectl get service web

##add some file 
cat > .github/workflows/deploy-test.yaml << 'EOF'
<code>
EOF

