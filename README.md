# RAPiD adapter source

This is the project fork of `duanzhiihao/RAPiD`, trimmed for use as an
inference dependency from the parent `deck` project.

Original project:

- https://github.com/duanzhiihao/RAPiD
- RAPiD: Rotation-Aware People Detection in Overhead Fisheye Images

The parent project imports only the model and post-processing code through
`deck/src/infra/detectors/rapid.py`.

Weights are not stored in this submodule. The parent project downloads the
pretrained checkpoint into `ROOT/models` when the RAPiD detector backend is
used.
