pipeline {
    agent none
    parameters {
        booleanParam(
            name: 'RUN_WINDOWS',
            defaultValue: false,
            description: 'Run Windows build and tests'
        )
    }
    options {
        timeout(time: 120, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    stages {
        stage('PR Verification') {
            matrix {
                axes {
                    axis {
                        name 'JAVA_VERSION'
                        values '11', '21'
                    }
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                when {
                    beforeAgent true
                    expression {
                        return shouldRun(env.PLATFORM, params.RUN_WINDOWS)
                    }
                }
                agent {
                    label "${env.PLATFORM == 'windows' ? 'windows' : ''}"
                }
                environment {
                    LT_ARTIFACTORY_USERNAME = credentials('wasdev.artifactory.username')
                    LT_ARTIFACTORY_PASSWORD = credentials('wasdev.artifactory.password')
                }
                stages {
                    stage('Checkout liberty-arquillian') {
                        steps {
                            checkout scm
                        }
                    }
                    stage('Build and Test') {
                        steps {
                            script {
                                performBuild(env.PLATFORM, env.JAVA_VERSION)
                            }
                        }
                    }
                }
                post {
                    always {
                        script {
                            performPost(env.PLATFORM, env.JAVA_VERSION)
                        }
                    }
                }
            }
        }
    }
}

// --- Helper Functions to prevent Jenkins "Method too large" error  ---

// Mirrors .github/workflows/maven.yml, which runs on both ubuntu and windows with Java 11, 17 and 21.
// Windows cells only run when RUN_WINDOWS is selected.
def shouldRun(platform, runWindows) {
    return platform == 'linux' || (platform == 'windows' && runWindows)
}

def performBuild(platform, javaVersion) {
    def cell = "${platform} / Java ${javaVersion}"
    def jdkTool = platform == 'linux' ? "jdk${javaVersion}" : "windows-jdk${javaVersion}"
    def jdkHome = tool name: jdkTool, type: 'jdk'
    if (platform == 'linux') {
        def located = sh(
            label: "[${cell}] Locate JDK home",
            script: "find ${jdkHome} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
            returnStdout: true
        ).trim()
        if (located) {
            jdkHome = located
        }
    }

    withEnv([
        "JAVA_HOME=${jdkHome}",
        "PATH+JDK=${jdkHome}/bin"
    ]) {
        runCmd(platform, "[${cell}] java -version", 'java -version')
        withArtifactory {
            // Same steps as the "Build with Maven" step of the GitHub workflow
            runCmd(platform, "[${cell}] mvn clean install", "mvn -V clean install -ntp -s \"${settingsFile(platform)}\"")
            runCmd(platform, "[${cell}] mvn verify -Pit", "mvn verify -Pit -U -ntp -s \"${settingsFile(platform)}\"")
        }
        // Same as the "Run Gradle tests" step of the GitHub workflow
        dir('gradle-tests') {
            runCmd(platform, "[${cell}] Gradle tests", platform == 'linux' ? './gradlew clean build -i -s' : 'gradlew.bat clean build -i -s')
        }
    }
}

def performPost(platform, javaVersion) {
    def displayName = platform == 'linux' ? 'Linux' : 'Windows'
    // Maven unit tests, Maven integration tests (invoker clones to target/it) and Gradle tests
    junit(
        allowEmptyResults: true,
        testResults: '**/surefire-reports/TEST-*.xml, **/failsafe-reports/TEST-*.xml, gradle-tests/**/build/test-results/**/TEST-*.xml',
        checksName: "${displayName} / Java ${javaVersion}"
    )
}

def runCmd(platform, label, script) {
    if (platform == 'linux') {
        sh(label: label, script: script)
    } else {
        bat(label: label, script: script)
    }
}

def settingsFile(platform) {
    return platform == 'linux' ? '$LT_ARTIFACTORY_SETTINGS_FILE' : '%LT_ARTIFACTORY_SETTINGS_FILE%'
}

// Runs the body with the Liberty Tools Artifactory mirror settings.xml available as
// LT_ARTIFACTORY_SETTINGS_FILE (credentials come from the matrix environment block).
def withArtifactory(Closure body) {
    configFileProvider([
        configFile(fileId: 'liberty.tools.artifactory.settings.xml', variable: 'LT_ARTIFACTORY_SETTINGS_FILE')
    ]) {
        body()
    }
}
