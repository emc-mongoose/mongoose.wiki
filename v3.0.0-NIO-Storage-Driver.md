# Introduction

Used for the filesystem (few worker threads, many concurrent open 
files) to address the "C10K"-like problem resolution for the 
filesystem interface. The performance improvement is expected in case 
of a distributed filesystem testing.
