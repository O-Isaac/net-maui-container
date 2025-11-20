# Usa la imagen oficial de .NET 9 SDK

FROM mcr.microsoft.com/dotnet/sdk:9.0

# Instala dependencias y Java (requerido por Android SDK)

RUN apt-get update && \
apt-get install -y wget unzip openjdk-11-jdk git && \
rm -rf /var/lib/apt/lists/*

# Instala Android Command Line Tools

RUN mkdir -p /usr/local/android-sdk/cmdline-tools && \
cd /usr/local/android-sdk && \
wget https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip -O cmdline-tools.zip && \
unzip cmdline-tools.zip -d cmdline-tools && \
rm cmdline-tools.zip

# Variables de entorno

ENV ANDROID_SDK_ROOT=/usr/local/android-sdk
ENV PATH=$PATH:/usr/local/android-sdk/cmdline-tools/bin:/usr/local/android-sdk/platform-tools
