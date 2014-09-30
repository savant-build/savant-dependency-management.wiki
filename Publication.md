Publishing artifacts is the process of copying the artifacts into a Savant repository or local cache (which is just a local Savant repository). To publish artifacts you need the define the publication and the workflow used to publish it.

The **org.savantbuild.dep.DependencyService** interface provides the **publish** method that is used to publish artifacts. Here is an example of constructing the necessary Objects and publishing an integration build of an artifact:

```java
Output output = new SystemOutOutput(false);
Artifact artifact = new Artifact("com.example:my-project:1.0.0-{integration}", MapBuilder.simpleMap(License.ApacheV2_0, null))
ArtifactMetaData amd = new ArtifactMetaData(dependencies, MapBuilder.simpleMap(License.ApacheV2_0, null));
Publication publication = new Publication(artifact, amd,
    Paths.resolve("build/jars/my-project-1.0.0.jar"),
    Paths.resolve("build/jars/my-project-1.0.0-src.jar"));
PublishWorkflow workflow = new PublishWorkflow(new CacheProcess(output));
DependencyService service = new DefaultDependencyService(output);
service.publish(publication, workflow);
```

This instructs Savant to publish an integration build of the artifact **com.example:my-project:1.0.0** to the local cache (~/.savant/cache). The **Publication** object takes two files for the artifact, the main artifact file and the source file.

# Remote Publication

To publish an artifact to a remote repository, you simply need to change the PublishWorkflow like this:

```java
Output output = new SystemOutOutput(false);
Artifact artifact = new Artifact("com.example:my-project:1.0.0", MapBuilder.simpleMap(License.ApacheV2_0, null))
ArtifactMetaData amd = new ArtifactMetaData(dependencies, MapBuilder.simpleMap(License.ApacheV2_0, null));
Publication publication = new Publication(artifact, amd,
    Paths.resolve("build/jars/my-project-1.0.0.jar"),
    Paths.resolve("build/jars/my-project-1.0.0-src.jar"));
PublishWorkflow workflow = new PublishWorkflow(new SVNProcess(output, "http://svn.mycompany.com, null, null));
DependencyService service = new DefaultDependencyService(output);
service.publish(publication, workflow);
```

This publishes the same artifact to a SubVersion repository. This type of publication is used when a project is released.