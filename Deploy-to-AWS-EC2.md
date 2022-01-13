I'm using AWS EC2 (t2.micro) with Ubuntu 20.04.

## Install docker

Please install docker following the [official docs](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

## Install docker-compose

Please install docker-compose following the [official docs](https://docs.docker.com/compose/install/#install-compose-on-linux-systems)

You should be able to run:

```
sudo docker --version
sudo docker-compose --version
```

## Provide notebooks

The easiest way to get notebooks on AWS EC2 machine is to use GitHub. My example repository is https://github.com/pplonski/mercury_demo_1

I clone it in the home directory in AWS EC2:

```
git clone https://github.com/pplonski/mercury_demo_1.git
```

## Get Mercury 

The next step is to get the Mercury code. Please run the following code in the home directory in AWS EC2:

```
git clone https://github.com/mljar/mercury.git
```

## Edit `.env` file

Please change directory to `mercury` and copy `.env.example` to `.env` file:

```
cd mercury
cp .env.example .env
```