Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"

  config.vm.define "monitoring" do |monitoring|
    monitoring.vm.hostname = "monitoring"
    monitoring.vm.network "private_network", ip: "192.168.56.10"
    monitoring.vm.network "forwarded_port", guest: 22, host: 2201, id: "ssh"
    monitoring.vm.provider "virtualbox" do |vb|
      vb.name = "corex-lite-monitoring"
      vb.memory = 2048
      vb.cpus = 2
    end
  end

  config.vm.define "worker1" do |worker1|
    worker1.vm.hostname = "worker1"
    worker1.vm.network "private_network", ip: "192.168.56.11"
    worker1.vm.network "forwarded_port", guest: 22, host: 2202, id: "ssh"
    worker1.vm.provider "virtualbox" do |vb|
      vb.name = "corex-lite-worker1"
      vb.memory = 1024
      vb.cpus = 1
    end
  end

  config.vm.define "worker2" do |worker2|
    worker2.vm.hostname = "worker2"
    worker2.vm.network "private_network", ip: "192.168.56.12"
    worker2.vm.network "forwarded_port", guest: 22, host: 2203, id: "ssh"
    worker2.vm.provider "virtualbox" do |vb|
      vb.name = "corex-lite-worker2"
      vb.memory = 1024
      vb.cpus = 1
    end
  end
end