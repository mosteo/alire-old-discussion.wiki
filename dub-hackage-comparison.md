D means dub, H means hackage.

1. Storage
 1. D requires submitting a git repository url.
 2. H requires submitting a zipped archive.

2. Index of packages
 1. D: couldn't locate the internal format, but once the repository is checked out a .json/.sdl file is used for metadata.
 2. H: a [plaintext file](http://hackage.haskell.org/packages/index.tar.gz) lists name/version/metadata file tuples that are used by the cabal tool somehow.

3. Retrieval
 1. D: the dub tool fetches the repositories and lays out everything for compilation. It can optionally compile/run.
 2. H: cabal tool is similar, but fetches submitted tarballs.
 3. Both are available as source, precompiled, and packaged in main distros.

4. Consistency enforcement
 1. D: http://semver.org versioning is used for tags within the repositories. The package metadata indicates which version ranges are allowed.
 2. H: A custom versioning system quite similar to semver is used to label tarballs.

5. Updates
 1. D: repositories are fetched twice an hour looking for new version tags, that become available to other libs as dependencies.
 2: H: new tarballs have to be uploaded, initially as candidates that are later manually promoted.

6. Maintenance
 1. D: The submitter must ensure metadata is proper and things work out (I think), so no further maintenance.
 2. H: Each package has a set of maintainers. There are mechanisms for adoption of unmaintained packages.

7. Extras
 1. The dub tool can be used to generate a project skeleton and change the metadata in preparation for compilation. In general seems more mature (but I could be wrong) and supports several compilers/targets/configurations.
 2. dub somehow tackles platform-specific config drawing from the metadata.