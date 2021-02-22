We are running an [IPFS-Cluster](https://cluster.ipfs.io/) with the following endpoints publicly available:

- IPFS-Gateway

  - ![GET](https://img.shields.io/badge/-GET-blue) [https://ipfs.lukso.network/ipfs/QmbK51iHKSDsEHdALnjrQMtb87drBFZFHRbme1fCJsEePg](https://ipfs.lukso.network/ipfs/QmbK51iHKSDsEHdALnjrQMtb87drBFZFHRbme1fCJsEePg)

- IPFS-Cluster

  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/add](https://docs.ipfs.io/reference/http/api/#api-v0-add)
  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/block](https://docs.ipfs.io/reference/http/api/#api-v0-add)
  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/get](https://docs.ipfs.io/reference/http/api/#api-v0-add)
  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/dag/put](https://docs.ipfs.io/reference/http/api/#api-v0-add)
  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/object/data](https://docs.ipfs.io/reference/http/api/#api-v0-add)
  - ![POST](https://img.shields.io/badge/-POST-green "POST") `https://api.ipfs.lukso.network`[/api/v0/object/get](https://docs.ipfs.io/reference/http/api/#api-v0-add)

# Usage

## IPFS-API

The IPFS API endpoints mentioned above are public and do **not** require an API key.

> Keep in mind the available endpoints are limited to the ones mentioned above. Should you require an additional endpoint, feel free to open an issue here on Github, so we can look into it.

## Install `ipfs-http-client`

```bash
npm i --save ipfs-http-client
```

Documentation: [https://www.npmjs.com/package/ipfs-http-client#install](https://www.npmjs.com/package/ipfs-http-client#install)

## Initialize the Client

```javascript
import ipfsClient from "ipfs-http-client";

const ipfs = ipfsClient({
  protocol: "https",
  host: "api.ipfs.lukso.network",
  port: 443,
});
```

Documentation: [https://github.com/ipfs/js-ipfs/tree/master/packages/ipfs-http-client#readme](https://github.com/ipfs/js-ipfs/tree/master/packages/ipfs-http-client#readme)

## IPFS-Gateway

To render an image you will need to use the IFPS-Gateway URL as the `src` of the `<img>` tag.

```html
<img
  src="https://ipfs.lukso.network/ipfs/QmbK51iHKSDsEHdALnjrQMtb87drBFZFHRbme1fCJsEePg"
/>
```

<img
  src="https://ipfs.lukso.network/ipfs/QmbK51iHKSDsEHdALnjrQMtb87drBFZFHRbme1fCJsEePg"
/>

If you require more in-depth examples, head over to the [IPFS docs](https://docs.ipfs.io/reference/).

<!-- # Repository

[https://github.com/lukso-network/backend-ipfs](https://github.com/lukso-network/backend-ipfs) -->
