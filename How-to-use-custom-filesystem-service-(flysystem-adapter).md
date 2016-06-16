Extend/override ElFinderConfigurationReader class and add 

```php
case 'custom':
     $service = $this->container->get($serviceName);

     if (is_object($service) && $service instanceof Filesystem) {
           $filesystem = $service;
     }

     if (is_object($service) && $service instanceof AdapterInterface) {
           $filesystem = new Filesystem($service);
     }

     break;
```

config.yml

Add the following configuration
```yaml
oneup_flysystem:
    adapters:
        adiuvo_cms_adapter_public:
            rackspace:
                lazy: true
                container: adiuvo_cms.opencloud_public_container

    filesystems:
        adiuvo_cms_public:
            adapter: adiuvo_cms_adapter_public
            alias: filesystem_public
            plugins:
              - adiuvo_cms.flysystem.plugin.rackspace_public_url
```