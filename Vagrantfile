# -*- mode: ruby -*-
# vi: set ft=ruby :

VAGRANTFILE_API_VERSION = "2"

ENV["VAGRANT_DEFAULT_PROVIDER"] = "virtualbox"
ENV["LC_ALL"] = "en_US.UTF-8"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|

  config.vm.provider :virtualbox do |vb|
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
    vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
    vb.memory = 4096
    vb.cpus = 2
  end

  config.ssh.insert_key = false

  config.vm.define "app" do |app|
    app.vm.box = "bento/ubuntu-24.04"
    app.vm.hostname = "app-server"

    app.vm.network "private_network", ip: "192.168.60.15"

    app.vm.network "forwarded_port", guest: 80, host: 8080, protocol: "tcp"
    app.vm.network "forwarded_port", guest: 443, host: 8443, protocol: "tcp"

    app.vm.provision :shell, inline: <<-SHELL
      set -e

      echo "root:rootroot" | chpasswd
      timedatectl set-timezone Europe/Moscow

      apt-get update
      apt-get install -y python3
    SHELL

    app.vm.provision "ansible" do |ansible|
      ansible.playbook = "playbook.yml"
      ansible.become = true
      ansible.config_file = "ansible.cfg"

      ansible.extra_vars = {
        ansible_python_interpreter: "/usr/bin/python3",
        instance_server: "production"
      }

      # ansible.verbose = "vvv"
    end
  end

end
