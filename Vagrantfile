DOMINIO = "ignacio.test"

MAQUINAS = {
    "dns" => "192.168.57.5",
    "ldap" => "192.168.57.8",
    "negocio" => "192.168.57.7"
}

Vagrant.configure("2") do |config|
    config.vm.box = "debian/bookworm64"

    config.vm.provider "virtualbox" do |vb|
        vb.memory = 512
        vb.cpus = 1
    end

    MAQUINAS.each do |nombre, ip|
        config.vm.define nombre do |m|
            m.vm.hostname = "#{nombre}.#{DOMINIO}"
            m.vm.network "private_network", ip: ip
            m.vm.provision "shell", path: "provision/#{nombre}.sh"
        end
    end
end