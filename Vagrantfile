Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-22.04"
  config.vm.box_version = "202502.21.0"
  
  config.vm.define "web" do |web|
    web.vm.hostname = "web"
    web.vm.network "private_network", ip: "192.168.10.10"

    web.vm.provider "virtualbox" do |vb|
      vb.memory = 1024   
      vb.cpus = 1        
    end

    web.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "playbook.yml"
      ansible.inventory_path = "/vagrant/inventory"
      ansible.extra_vars = { ansible_user: "vagrant", target: "web" }
    end
  end

  config.vm.define "monitor" do |mon|
    mon.vm.hostname = "monitor"
    mon.vm.network "private_network", ip: "192.168.10.20"

    mon.vm.provider "virtualbox" do |vb|
      vb.memory = 2048   
      vb.cpus = 2        
    end

    mon.vm.provision "ansible_local" do |ansible|
      ansible.playbook = "playbook.yml"
      ansible.inventory_path = "/vagrant/inventory"
      ansible.extra_vars = { ansible_user: "vagrant", target: "monitor" }
    end
  end

end