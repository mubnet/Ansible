Vagrant.configure("2") do |config|
  # default box for all machines
  config.vm.box = "bento/rockylinux-9"
  # VM 1
  config.vm.define "vm1" do |vm|
    vm.vm.hostname = "vm1"
    config.vm.network "private_network", type: "dhcp"
    config.vm.provider "vmware_desktop" do |v|
      v.memory = "1024"
      v.cpus = 2
    end
  end
  config.vm.provision "ansible" do |ansible|
   ansible.playbook = "playbook.yaml"
  end
end 