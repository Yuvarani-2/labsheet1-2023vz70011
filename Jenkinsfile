pipeline {
agent any
stages {
stage('Checkout') {
steps {
git branch: 'main', url: 'https://github.com/Yuvarani-2/labsheet1-2023vz70011.git'
}
}
stage('Test') {
steps {
// Create virtual env
sh 'python3 -m venv venv'
// Install pytest
sh './venv/bin/pip install pytest'
// Run tests
sh './venv/bin/pytest test_calculator.py'
}
}
stage('Package') {
    steps {
        sh 'mkdir -p dist'
        sh 'touch dist/calculator-1.0.0.whl'
    }
}
}
}
