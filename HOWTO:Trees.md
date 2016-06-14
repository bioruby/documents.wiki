This page is under construction.

This HOWTO is translated from [BioPerl HOWTO:Trees](http://www.bioperl.org/wiki/HOWTO:Trees). The original document is copyright Jason Stajich. It can be copied and distributed under the terms of the [[Perl Artistic License|Perl_Artistic_License]].

Author
------

[[Jason Stajich|Jason_Stajich]], Dept. [Molecular Genetics and Microbiology](http://mgm.duke.edu), [Institute for Genome Sciences and Policy](http://www.genome.duke.edu), [Duke University](http://www.duke.edu). <jason-at-bioperl.org>

Copyright
---------

This document is copyright [[Jason Stajich|Jason_Stajich]]. It can be copied and distributed under the terms of the [[Perl Artistic License|Perl_Artistic_License]].

Revision History
----------------

|---|---|
|Revision 0.1 2003-12-01 JES|First version|
|Revision 0.2 2004-11-05 BIO|Add SVG section and links|
|Revision 0.3 2005-07-11 JES|Explore Node objects more|
|Revision 0.4 [[Torst|User:Tseemann]] 05:49, 22 December 2005 (EST)|Wiki version|

Abstract
--------

This [[HOWTO|HOWTO]] intends to show how to use the [[BioRuby|BioRuby]] Tree objects to manipulate phylogenetic trees. It shows how to read and write trees, query them for information about specific nodes or overall statistics, and create pictures of trees. Advanced topics include discussion of generating random trees and extensions of the basic structure for integration with other modules in [[BioRuby|BioRuby]].

Introduction
------------

Generating and manipulating phylogenetic trees is an important part of modern systematics and molecular evolution research. The construction of trees is the subject of a rich literature and active research. This [[HOWTO|HOWTO]] and the modules described within are focused on querying and manipulating trees once they have been created.

The data we intend to capture with these objects concerns the notion of Trees and their Nodes. A Tree is made up of Nodes and the relationships which connect these nodes. The basic representation of parent and child nodes is intended to represent the directionality of evolution. This is to capture the idea that some ancestral species gave rise, through speciation events, to a number of child species. The data in the trees need not be a strictly bifurcating tree (or binary trees to the [[computer science|Wp:computer_science]] types), and a parent node can give rise to 1 or many child nodes.

In practice there are just a few main objects, or modules, you need to know about. There is the main Tree object [Bio::Tree](http://bioruby.org/rdoc/classes/Bio/Tree.html) which is the main entry point to the data represented by a tree. A Node is represented generically by [Bio::Tree::Node](http://bioruby.org/rdoc/classes/Bio/Tree/Node.html), however there would be subclasses of this object to handle particular cases where we need a richer object. The connections between Nodes are described by using [Bio::Tree::Edge](http://bioruby.org/rdoc/classes/Bio/Tree/Edge.html). Unlike BioPerl, Nodes do not have any pointers or references. An Edge object has just two pointers to Nodes to be connected. The two Nodes are equally treated, and no parents-children relationships are recorded in the Edge objects. Unlike BioPerl, data specific to nodes, like bootstrap values and labels, are stored in the Node objects, and data specific to edges, like distances, are stored in the Edge objects. The Bio::Tree object is just a container for some summary information about the tree, nodes and edges in the tree, and a description of the tree's root node.

Reading and Writing Trees
-------------------------

Trees are used to represent the ancestry of a collection of taxa, sequences, or populations.

Using [Bio::FlatFile](http://bioruby.org/rdoc/classes/Bio/FlatFile.html) one can read trees from files or datastreams and create Bio::Tree objects. This is analogous to how we read sequences from sequence files with Bio::FlatFile to create [[BioRuby|BioRuby]] sequence objects which can be queried and manipulated. Similarly we can write Bio::Tree objects out to string representations like the [[Newick|Newick_tree_format]] or [[New Hampshire tree formats|New_Hampshire_tree_format]] which can be printed to a file, a datastream, stored in database, etc.

The main module for reading ~~and writing~~ trees is the Bio::FlatFile factory class which calls several driver classes. These drivers include [Bio::Newick](http://bioruby.org/rdoc/classes/Bio/Newick.html) for [[New Hampshire|New_Hampshire_tree_format]] or [[Newick tree format|Newick_tree_format]], and for the [[New Hampshire extended tree format|New_Hampshire_extended_tree_format]] from [Sean Eddy](http://selab.janelia.org) and [Christian Zmasek](http://www.phylogenomics.us/people/zmasek/) as part of their [RIO, Forrester and ATV](http://www.phylosoft.org/forester/) system <cite>RIO,ATV,SDI</cite>. The parser [Bio::Nexus](http://bioruby.org/rdoc/classes/Bio/Nexus.html) supports parsing tree data from PAUP's Nexus format. However this driver currently only supports parsing, not writing, of [[Nexus tree format|Nexus_tree_format]] tree files. ~~There are also modules for [[lintree tree format|Lintree_tree_format]] and [[Pagel tree format|Pagel_tree_format]] for writing these formats out.~~ The [[phyloxml tree format|Phyloxml_tree_format]] will be supported in the future.

By default, Bio::Newick automatically determines whether the internal nodes id encode bootstrap values instead of IDs or not. If you do not like the default behavior, giving appropriate :bootstrap_style option to Bio::Newick.new. This is only valid for the ~~[[Nexus|Nexus_tree_format]] and~~ [[Newick tree formats|Newick_tree_format]].

### Example Code

Here is some code which will read in a Tree from a file called "tree.tre" and produce a Bio::Tree object which is stored in the variable tree.

Like most modules which do input/output you can also specify an IO object instead of the filename.

``` {.ruby}
require "bio"
# parse in newick/new hampshire format
input = Bio::FlatFile.open(Bio::Newick, "tree.tre")
tree = input.next_entry.tree
```

Once you have a Tree object you can do a number of things with it. These are all methods required in Bio::Tree.

For example try these two difference example scripts that read in a tree data and prints out the the node ids and bootstrap values. The first example assumes that internal node ids are Ids and not bootstrap values.

``` {.ruby}
require "bio"
treeio = Bio::FlatFile.open(Bio::Newick, DATA)
while newick = treeio.next_entry
  newick.options[:bootstrap_style] = :disabled
  tree = newick.tree
  #tree.reparse
  tree.each_node do |node|
    printf "id: %s bootstrap: %s\n", node.name || '', node.bootstrap || ''
  end
end
__END__
(((A:5,B:5)90:2,C:4)25:3,D:10);
```

The second is just the default behavior that Bio::Newick parser automatically moves the bootstrap values over from the internal node Ids.

``` {.ruby}
require "bio"
treeio = Bio::FlatFile.open(Bio::Newick, DATA)
while newick = treeio.next_entry
  tree = newick.tree
  tree.each_node do |node|
    printf "id: %s bootstrap: %s\n", node.name || '', node.bootstrap || ''
  end
end
__END__
(((A:5,B:5)90:2,C:4)25:3,D:10);
```

~~One can also explictly invoke this by calling just calling the move_id_to_bootstrap method on a tree.~~

Operations on Trees
-------------------

### Bio::Tree methods 1

Request the taxa (leaves of the tree).

``` {.ruby}
taxa = tree.leaves
```

Get the root node.

``` {.ruby}
root = tree.root
```

Get the total length of the tree (sum of all the branch lengths), which is only useful if the edges (connections between nodes) actually have the branch length stored, of course.

``` {.ruby}
total_length = tree.total_distance
```

### Bio::Tree methods 2

Bio::Tree has many functions which are useful for manipulating a Tree.

Find a particular node, either by name or by some other field that is stored in a Node.

``` {.ruby}
# find all the nodes named 'node1' (there should be only one)
nodes = tree.nodes.find_all { |x| x.name == 'node1' }
## find all the nodes which have description 'BMP'
# (???currently not available in BioRuby???)
#(perl) my @nodes = $tree->find_node(-description => 'BMP');
#nodes = tree.nodes.find_all { |x| x.name == 'BMP' }
# find all the nodes with bootstrap value of 70
nodes = tree.nodes.find_all { |x| x.bootstrap == 70 }
```

If you would like to do more sophisticated searches, like "find all the nodes with bootstrap values better than 70", you can easily implement this yourself.

``` {.ruby}
# Be careful that bootstrap value can be nil.
nodes = tree.nodes.find_all { |x| x.bootstrap and x.bootstrap > 70 }
```

Remove a Node from the Tree and update the graph (children/ancestor links) where the Node is an intervening one.

``` {.ruby}
# provide the node object to remove from the Tree
tree.remove_node(node)
# or specify the node Name to remove
# (be careful that all nodes named 'Node12' are removed)
tree.remove_node_if { |x| x.name == 'Node12' }
```

Get the lowest common ancestor for a set of Nodes. This method is used to find an internal Node of the Tree which can be traced, through its children, to the requested set of Nodes. It is used in the calculations of monophyly and paraphyly and in determining the distance between two nodes.

``` {.ruby}
# Provide a list of Nodes (strictly, they <del>don't</del> have to be in this tree)
lca = nodes.inject { |x,y| tree.lowest_common_ancestor(x, y) }
```

The above works for 2 or more nodes. For just 2 nodes,

``` {.ruby}
lca = tree.lowest_common_ancestor(node1, node2)
```

Get the distance between two nodes by adding up the branch lengths of all the connecting edges between two nodes.

``` {.ruby}
distances = tree.distance(node1, node2)
```

Perform a test of [[Wp:monophyly|Wp:monophyly]] for a set of nodes and a given outgroup node. This means the common ancestor for the members of the internal_nodes group is more recent than the common ancestor that any of them share with the outgroup node.

(coming soon)

Perform a test of [[Wp:paraphyly|Wp:paraphyly]] for a set of nodes and a given outgroup node. This means that a common ancestor 'A' for the members of the ingroup is more recent than a common ancestor 'B' that they share with the outgroup node and that there are no other nodes in the tree which have 'A' as a common ancestor before 'B'.

(coming soon)

Re-root a tree, specifying a different node as the root (and a different node as the outgroup).

``` {.ruby}
# node can either be a Leaf node
# or it can be an internal node which will become the new
# root of the Tree
tree.root = node
```

Operations on Nodes
-------------------

(below is still under translation)
