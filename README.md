# Parkour athletes

I have obtained permission to feature and use content from

- Reagan Chan
- Calen Chan
- Silke Sollfrank
- Ronnie Shalvis

# Color palette

[https://coolors.co/663399-9e8fb2-eaf2ef-0f0e0e-897c80](https://coolors.co/663399-9e8fb2-eaf2ef-0f0e0e-897c80)

## Development

From the repository root, create the dedicated development container and install
the pinned Node toolchain and npm dependencies.

```sh
distrobox assemble create --file distrobox.ini
mise trust
mise run setup
mise run dev
```

Use `mise run build` for a production build and `mise run preview` to serve it.
The host needs mise, Distrobox and a container engine. Node and npm run inside
`parkourlang-dev`, which has its own home directory.
