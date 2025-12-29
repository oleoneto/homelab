Based on the knowledge sources, there's significant interest in using custom domains with Tailscale's ingress capabilities, but this feature isn't fully supported natively yet.

## Current Limitations

Currently, when using Tailscale's ingress features (like Funnel or the Kubernetes Operator's ingress capabilities), services are exposed using Tailscale's domain (*.ts.net) rather than custom domains. This creates challenges when you want to use your own domain names.

## Workarounds for Custom Domains with Tailscale Ingress

There is a workaround that has been reported to work for Kubernetes environments:

1. Deploy an `ingress-nginx` controller with the `loadBalancerClass` set to `tailscale`
2. Configure your ingress resources to use a custom ingress class (not the default `tailscale` class)
3. Use `external-dns` to create A records pointing to the Tailscale IP address in your internal DNS
4. Use `cert-manager` with DNS01 challenges to issue certificates for these internal ingresses

As one user reported:
> "I have circled back to this and now all our clusters running an internal `ingress-nginx` instance using the `tailscale` `loadBalancerClass` and I'm using `external-dns` to create A records (for the 100.x.x.x tailnet IP of `ingress-nginx`) in our internal DNS (Azure Private DNS Zone) so the records are not visible publicly." [Github Issue #12709](https://github.com/tailscale/tailscale/issues/12709)

## Why CNAME Records Don't Work

It's important to note that simply creating a CNAME record from your custom domain to the Tailscale domain doesn't work because:

> "CNAME does not work because all tailscale sees (via SNI) is the CNAMEd name (mycooldomain.com) and does not know where to route the connection. SNI only indicates the requested domain, not the resolved alias." [Github Issue #11563](https://github.com/tailscale/tailscale/issues/11563)

## Feature Requests

There are multiple open feature requests for custom domain support:
- For Tailscale Funnel: [Github Issue #11563](https://github.com/tailscale/tailscale/issues/11563)
- For Kubernetes Operator: [Github Issue #12709](https://github.com/tailscale/tailscale/issues/12709)
- For MagicDNS: [Github Issue #4221](https://github.com/tailscale/tailscale/issues/4221)

These feature requests indicate that Tailscale is aware of the need for custom domain support, but it hasn't been implemented yet.

---
Based on the knowledge sources, there are a few approaches to expose an nginx ingress via a custom domain with Tailscale. Here are the main options:

## Using ingress-nginx with Tailscale loadBalancerClass

You can run an ingress-nginx controller with the Tailscale loadBalancerClass and then use external-dns to create DNS records for your custom domain pointing to the Tailscale IP:

1. Deploy ingress-nginx with a custom ingress class and the Tailscale loadBalancerClass:
```yaml
controller:
  service:
    loadBalancerClass: tailscale
  ingressClassResource:
    name: tailscale-custom-ingress
    controllerValue: k8s.io/ingress-nginx
```

2. Use external-dns to create A records for your custom domain pointing to the Tailscale IP (100.x.x.x) in your DNS provider

3. Use cert-manager with DNS01 challenges to issue certificates for your custom domains

This approach was confirmed working by users in the [Tailscale operator custom domains issue](https://github.com/tailscale/tailscale/issues/12709).

## Current limitations with native Tailscale IngressClass

The native Tailscale IngressClass currently has limitations with custom domains:

1. It only supports TLS with MagicDNS names (hostname.tailnet.ts.net)
2. It uses LetsEncrypt certificates for these domains
3. There's no direct support for custom domains (like example.com)

Several feature requests have been opened to address this:
- [Custom domains for magic DNS](https://github.com/tailscale/tailscale/issues/4221)
- [Custom domains with tailscale IngressClass](https://github.com/tailscale/tailscale/issues/12709)
- [Custom domains for Tailscale Funnel](https://github.com/tailscale/tailscale/issues/11563)

## Alternative approach with Tailscale proxy

You could also use a Tailscale proxy to expose your service, as described in the [Kubernetes documentation](https://tailscale.com/kb/1185/kubernetes#sample-proxy), but this doesn't directly solve the custom domain issue.

The most complete current solution is the first approach - using ingress-nginx with Tailscale loadBalancerClass and managing your own DNS records and certificates.

---
# Custom domain SSL certificates with Tailscale's Kubernetes ingress controller
Based on the knowledge sources, I understand you're asking about using custom domain SSL certificates with Tailscale's Kubernetes ingress controller functionality.

Currently, Tailscale's Kubernetes operator has a limitation when it comes to custom domains and certificates. By default, when you use the Tailscale ingress class, it provisions TLS certificates for the MagicDNS name (*.ts.net) of the node using Let's Encrypt, rather than supporting custom domains with your own certificates.

Several users have requested this feature, as documented in GitHub issues. For example, in issue #12709, users want to be able to use their own certificates from Let's Encrypt (including wildcard certificates) with the Tailscale ingress class [FR: tailscale operator: Add support for custom domains with tailscale IngressClass](https://github.com/tailscale/tailscale/issues/12709).

There's also a similar request in issue #15196 where a user specifically wants to use their own wildcard certificate from Let's Encrypt [Use My Custom Domain For the Tailnets](https://github.com/tailscale/tailscale/issues/15196).

As a workaround, some users have reported success with the following approach:
1. Create an `ingress-nginx` load balancer with a custom ingress class
2. Set the `loadBalancerClass` to `tailscale`
3. Point a domain with an A record at the internal (tailnet) IP
4. Use cert-manager with DNS01 challenge to obtain certificates

This approach allows you to leverage Tailscale's networking while using your own domain and certificate management tools.

Another user mentioned a complete workaround involving:
- Running an internal `ingress-nginx` instance using the `tailscale` `loadBalancerClass`
- Using `external-dns` to create A records for the Tailscale IP in their internal DNS
- Configuring Tailscale's DNS settings for Split DNS for internal domains
- Issuing certificates with `cert-manager` using DNS01 challenges

These issues are still open, indicating that native support for custom domains and certificates with the Tailscale ingress class is not yet implemented, but there are workable alternatives using the combination of Tailscale's networking with standard Kubernetes tools.
